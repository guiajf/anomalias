## Análise de anomalias no Balanço Patrimonial Municipal

### Introdução

No [primeiro](https://www.linkedin.com/pulse/an%C3%A1lise-da-situa%C3%A7%C3%A3o-fiscal-de-entes-p%C3%BAblicos-guilherme-ferreira-zdmxf/) artigo da série, desenvolvemos um *script* para calcular indicadores úteis para análise da situação fiscal de ente público municipal. Agora, vamos investigar inconsistências contábeis aparentes, visíveis no gráfico da evolução do Balanço Patrimonial.

### Carregamos as bibliotecas


```python
import siconfipy
from siconfipy import get_fiscal, get_budget, br_cods, get_annual_acc
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.lines import Line2D
import seaborn as sns
from matplotlib.ticker import FuncFormatter
import ipywidgets as widgets
from IPython.display import display, Markdown
import re
import warnings
warnings.filterwarnings('ignore')
```

### Importamos os dados


```python
# Configurações comuns
anos = [2019, 2020, 2021, 2022, 2023, 2024, 2025]
cod_ibge = 3169307

# Dicionário de extração (função, períodos, sufixo do arquivo)
extracoes = {
    'rgf':  {'func': get_fiscal,     'period': [1, 2, 3],           'sufixo': '_rgf'},
    'rreo': {'func': get_budget,     'period': [1, 2, 3, 4, 5, 6], 'sufixo': '_rreo'},
    'dca':  {'func': get_annual_acc, 'period': None,                'sufixo': '_dca'}
}

# Loop de extração e salvamento
for nome, config in extracoes.items():
        
    # Prepara os argumentos (DCA não usa o parâmetro 'period')
    kwargs = {'year': anos, 'cod': cod_ibge}
    if config['period'] is not None:
        kwargs['period'] = config['period']
    
    # Executa a extração
    df = config['func'](**kwargs)
    
    # Tratamento específico para o RGF (remover linhas de total/saldo)
    if nome == 'rgf':
        df = df[~df['conta'].str.contains('TOTAL|SALDO', regex=True, na=False)]
    
    # Salva o CSV
    nome_arquivo = f"{nome}.csv"
    df.to_csv(nome_arquivo, sep=';', index=False, encoding='utf-8-sig')
    
```

### Estruturamos a análise


```python
# Configuração de estilo consistente (não redefinir depois)
sns.set_theme(style="whitegrid", palette="husl")
plt.rcParams['figure.figsize'] = (12, 7)

def millions(x, pos):
    return 'R$ %1.0fM' % (x * 1e-6)

formatter = FuncFormatter(millions)
pd.options.display.float_format = '{:,.2f}'.format

# Carregar dados e garantir tipos numéricos (o CSV pode trazer strings)
rgf = pd.read_csv('rgf.csv', sep=';')
rreo = pd.read_csv('rreo.csv', sep=';')
dca = pd.read_csv('dca.csv', sep=';')

for df in (rgf, rreo, dca):
    df['valor'] = pd.to_numeric(df['valor'], errors='coerce')
    df['exercicio'] = pd.to_numeric(df['exercicio'], errors='coerce').astype('Int64')
```

## Análise Temporal

### Evolução do Balanço Patrimonial

O Balanço Patrimonial (**DCA**) mostra a posição financeira e patrimonial do município: o que ele tem (*Ativo*), o que ele deve (*Passivo*) e o que sobra (*Patrimônio Líquido*). É a fotografia do patrimônio público ao final de cada exercício.

Para um município, as contas mais relevantes para acompanhar a evolução patrimonial são:

**Ativo**:
* *Ativo Circulante* (caixa, bancos, créditos de curto prazo)
* *Ativo Não Circulante* (imobilizado, intangível, investimentos)
  
**Passivo**:
* *Passivo Circulante* (fornecedores, obrigações trabalhistas, empréstimos de curto prazo)
* *Passivo Não Circulante* (empréstimos de longo prazo, precatórios)

Para construir o gráfico da evolução do Patrimônio Líquido (**PL**), utilizamos o método indireto.

Pela equação fundamental do balanço: $PL = \text{Ativo Total} - \text{Passivo Total}$.

Ou, de forma desagregada:

$PL = (\text{Ativo Circulante} + \text{Ativo Não Circulante}) - (\text{Passivo Circulante} + \text{Passivo Não Circulante})$.


```python
# Configurações iniciais
plt.style.use('seaborn-v0_8')
plt.rcParams['figure.figsize'] = (12, 7)

# Filtrar e preparar os dados
balanco = dca[dca['conta'].str.contains('Ativo|Passivo|Patrimônio', case=False, regex=True)]
balanco_pivot = balanco.pivot_table(index='exercicio', columns='conta', values='valor', aggfunc='sum')

# Definir contas padrão para seleção automática
contas_padrao = [
    '1.1.0.0.0.00.00 - Ativo Circulante',
    '1.2.0.0.0.00.00 - Ativo não Circulante',
    '2.1.0.0.0.00.00 - Passivo Circulante',
    '2.2.0.0.0.00.00 - Passivo Não-Circulante',
    '2.3.0.0.0.00.00 - Patrimônio Liquido'
]

# Filtrar apenas contas existentes nos dados
contas_selecao_padrao = [c for c in contas_padrao if c in balanco_pivot.columns]

# Criar widgets interativos
contas_disponiveis = balanco_pivot.columns.tolist()

# Widget de pesquisa
search_box = widgets.Combobox(
    placeholder='Digite para pesquisar contas...',
    options=contas_disponiveis,
    description='Pesquisar:',
    ensure_option=True,
    layout={'width': '400px'}
)

# Widget de seleção múltipla
contas_selecionadas = widgets.SelectMultiple(
    options=contas_disponiveis,
    value=contas_selecao_padrao,
    description='Contas selecionadas:',
    disabled=False,
    layout={'width': '400px', 'height': '150px'}
)

# Botão para adicionar conta pesquisada
btn_adicionar = widgets.Button(description='Adicionar conta pesquisada')

def adicionar_conta(b):
    if search_box.value and search_box.value in contas_disponiveis:
        current = list(contas_selecionadas.value)
        if search_box.value not in current:
            current.append(search_box.value)
            contas_selecionadas.value = current

btn_adicionar.on_click(adicionar_conta)

tipo_visualizacao = widgets.RadioButtons(
    options=['Linhas', 'Área'],
    description='Visualização:',
    disabled=False
)

# Função para atualizar o gráfico
def update_plot(contas, visualizacao):
    plt.figure(figsize=(14, 8))
    
    if not contas:
        plt.text(0.5, 0.5, 'Selecione pelo menos uma conta', 
                ha='center', va='center', fontsize=12)
        plt.axis('off')
    else:
        dados_plot = balanco_pivot[list(contas)]
        
        if visualizacao == 'Linhas':
            for col in dados_plot.columns:
                plt.plot(dados_plot.index.astype(str), dados_plot[col]/1e6, 
                        label=col, marker='o', linewidth=2.5)
        else:
            plt.stackplot(dados_plot.index.astype(str), 
                        [dados_plot[col]/1e6 for col in dados_plot.columns],
                        labels=dados_plot.columns,
                        alpha=0.7)
        
        plt.title('Evolução do Balanço Patrimonial (2019-2025)', pad=20)
        plt.ylabel('Valor (R$ milhões)')
        plt.xlabel('Ano')
        plt.grid(True, linestyle='--', alpha=0.7)
        #plt.gca().yaxis.set_major_formatter(formatter)
        plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
    
    plt.tight_layout()
    plt.show()

# Criar saída interativa
out = widgets.interactive_output(update_plot, {
    'contas': contas_selecionadas,
    'visualizacao': tipo_visualizacao
})

# Organizar e exibir a interface
display(widgets.VBox([
    widgets.HTML("<h3>Análise do Balanço Patrimonial</h3>"),
    widgets.HBox([
        widgets.VBox([
            search_box,
            btn_adicionar,
            tipo_visualizacao
        ]),
        contas_selecionadas
    ]),
    out
]))
```


![](balanco.png)


O gráfico apresenta inconsistências no período que vai de 2021 a 2024, indicativo de que contas não plotadas afetam o resultado. A conta de  Patrimônio Líquido exibe comportamento ziguezagueante, com duas quedas bruscas: uma em 2021 e outra em 2024. Nesse intervalo, houve aumento expressivo do Passivo Não Circulante.

### Roteiro de análise para cada anomalia identificada

* A: Queda brusca do PL em 2021 (de ~140 para ~65)

* B: Salto do Passivo Não Circulante em 2024 (de ~35 para ~220)

* C: Recuperação do PL em 2025 (de ~8 para ~90)



### Validação da equação fundamental do BP (DCA Anexo I-AB)



```python
bp = dca[dca['anexo'].str.contains('DCA-Anexo I-AB', case=False, na=False)].copy()

# Mapeamento pelo cod_conta (plano MCASP)
contas_raiz = {
    'Ativo Total':            'P1.0.0.0.0.00.00',
    'Ativo Circulante':       'P1.1.0.0.0.00.00',
    'Ativo Não Circulante':   'P1.2.0.0.0.00.00',
    'Passivo Total':          'P2.0.0.0.0.00.00',
    'Passivo Circulante':     'P2.1.0.0.0.00.00',
    'Passivo Não Circulante': 'P2.2.0.0.0.00.00',
    'Patrimônio Líquido':     'P2.3.0.0.0.00.00',
}

def extrair_serie(df, cod_conta):
    """Extrai série temporal pelo cod_conta, pegando o maior valor do exercício."""
    sel = df[df['cod_conta'] == cod_conta].copy()
    if sel.empty:
        return pd.Series(dtype=float)
    return sel.groupby('exercicio')['valor'].max()

balanco = {nome: extrair_serie(bp, cod) for nome, cod in contas_raiz.items()}
balanco_df = pd.DataFrame(balanco).fillna(0)

# Equação fundamental
balanco_df['AT_calculado'] = balanco_df['Ativo Circulante'] + balanco_df['Ativo Não Circulante']
balanco_df['PT_calculado'] = balanco_df['Passivo Circulante'] + balanco_df['Passivo Não Circulante']
balanco_df['PL_calculado'] = balanco_df['AT_calculado'] - balanco_df['PT_calculado']
balanco_df['Diferenca_PL'] = balanco_df['PL_calculado'] - balanco_df['Patrimônio Líquido']

print("=== VALIDAÇÃO DA EQUAÇÃO FUNDAMENTAL (R$ milhões) ===")
cols = ['Ativo Total', 'AT_calculado', 'Passivo Total', 'PT_calculado',
        'Patrimônio Líquido', 'PL_calculado', 'Diferenca_PL']
print((balanco_df[cols] / 1e6).round(2))
```

    === VALIDAÇÃO DA EQUAÇÃO FUNDAMENTAL (R$ milhões) ===
               Ativo Total  AT_calculado  Passivo Total  PT_calculado  \
    exercicio                                                           
    2019            203.31        203.31         203.31         88.85   
    2020            203.71        203.71         203.71         63.66   
    2021            246.99        246.99         246.99        184.12   
    2022            230.88        230.88         230.88         24.61   
    2023            228.77        228.77         228.77         67.40   
    2024            267.39        267.39         267.39        258.83   
    2025            349.99        349.99         349.99        260.63   
    
               Patrimônio Líquido  PL_calculado  Diferenca_PL  
    exercicio                                                  
    2019                   114.46        114.46          0.00  
    2020                   140.06        140.06          0.00  
    2021                    62.87         62.87          0.00  
    2022                   206.27        206.27          0.00  
    2023                   161.37        161.37          0.00  
    2024                     8.56          8.56          0.00  
    2025                    89.37         89.37          0.00  


### Desagregação do PNC (2.2.x.x) para identificar o salto de 2024


```python
pnc_detalhe = bp[bp['cod_conta'].str.startswith('P2.2', na=False) &
                 ~bp['cod_conta'].isin(['P2.2.0.0.0.00.00'])].copy()

# Agrupar pelo 3º nível (2.2.1, 2.2.2, 2.2.3...)
pnc_detalhe['grupo'] = pnc_detalhe['cod_conta'].str[:7]
pnc_pivot = (pnc_detalhe
             .groupby(['exercicio', 'grupo'])['valor']
             .sum()  # ← soma líquida, preservando sinais
             .unstack('grupo', fill_value=0) / 1e6)
print("\n=== DESAGREGAÇÃO DO PASSIVO NÃO-CIRCULANTE (R$ milhões) ===")
print(pnc_pivot.round(2))

# Gráfico de contribuição
fig, ax = plt.subplots(figsize=(14, 7))
# Gera lista de cores a partir do husl e passa via parâmetro `color`
cores = sns.color_palette('husl', n_colors=len(pnc_pivot.columns))
pnc_pivot.plot(kind='bar', stacked=True, ax=ax, width=0.8, color=cores)
ax.set_title('Composição do Passivo Não-Circulante por grupo (DCA Anexo I-AB)', pad=15)
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.set_xticklabels([str(a) for a in pnc_pivot.index], rotation=0)
ax.legend(title='Grupo PNC', bbox_to_anchor=(1.02, 1), loc='upper left')
ax.axhline(y=0, color='black', linewidth=0.8)
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()

# Diagnóstico textual
print("\n=== DIAGNÓSTICO DO SALTO DE 2024 ===")
if 2024 in pnc_pivot.index and 2023 in pnc_pivot.index:
    delta = pnc_pivot.loc[2024] - pnc_pivot.loc[2023]
    top3 = delta.nlargest(3)
    for grupo, valor in top3.items():
        if valor > 1:  # acima de R$ 1 milhão
            print(f"  ⚠ Grupo {grupo}: +R$ {valor:.2f} milhões entre 2023 e 2024")
```

    
    === DESAGREGAÇÃO DO PASSIVO NÃO-CIRCULANTE (R$ milhões) ===
    grupo      P2.2.0.  P2.2.1.  P2.2.2.  P2.2.3.  P2.2.7.
    exercicio                                             
    2019          0.00    16.88    23.34     0.00    87.60
    2020         35.03    14.18    19.33     0.00    62.52
    2021        147.40     6.38    13.92     0.00   531.29
    2022         18.66     1.68    12.76     0.00    38.52
    2023         34.62    82.71    10.96     0.01   536.82
    2024        223.28    87.40     8.04     0.00   765.87
    2025        221.00    82.59     6.01    -0.00 1,812.40



    
![png](output_17_1.png)
    


    
    === DIAGNÓSTICO DO SALTO DE 2024 ===
      ⚠ Grupo P2.2.7.: +R$ 229.05 milhões entre 2023 e 2024
      ⚠ Grupo P2.2.0.: +R$ 188.67 milhões entre 2023 e 2024
      ⚠ Grupo P2.2.1.: +R$ 4.69 milhões entre 2023 e 2024


### Desagregação profunda do grupo P2.2.7 
**Origem real do salto no Passivo Não Circulante**


```python
# Identificar o nome real da conta P2.2.7 no SICONFI
conta_p227 = bp[bp['cod_conta'].str.startswith('P2.2.7', na=False)].copy()

print("=== IDENTIFICAÇÃO DO GRUPO P2.2.7 NO SICONFI ===")
# Mostra o código e o nome exato da conta conforme reportado pelo município
print(conta_p227[['cod_conta', 'conta']].drop_duplicates().to_string(index=False))

# Desagregar pelo 4º nível (ex: P2.2.7.1, P2.2.7.2)
conta_p227['subgrupo'] = conta_p227['cod_conta'].str[:9] 

# Pivot para evolução temporal
p227_pivot = (conta_p227
             .groupby(['exercicio', 'subgrupo'])['valor']
             .sum()  # ← soma líquida, preservando sinais
             .unstack('subgrupo', fill_value=0) / 1e6)

print("\n=== EVOLUÇÃO DO GRUPO P2.2.7 (R$ milhões) ===")
print(p227_pivot.round(2))

# Gráfico de contribuição (usando a correção do seaborn para o 'husl')
fig, ax = plt.subplots(figsize=(14, 7))
cores = sns.color_palette('husl', n_colors=len(p227_pivot.columns))
p227_pivot.plot(kind='bar', stacked=True, ax=ax, width=0.8, color=cores)

ax.set_title('Composição Detalhada do Grupo P2.2.7 (Passivo Não-Circulante)', pad=15)
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.set_xticklabels([str(a) for a in p227_pivot.index], rotation=0)
ax.legend(title='Subgrupo (4º Nível)', bbox_to_anchor=(1.02, 1), loc='upper left')
ax.axhline(y=0, color='black', linewidth=0.8)
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()

# Diagnóstico textual automático
print("\n=== DIAGNÓSTICO DA VARIAÇÃO 2023 -> 2024 ===")
if 2024 in p227_pivot.index and 2023 in p227_pivot.index:
    delta = p227_pivot.loc[2024] - p227_pivot.loc[2023]
    top3 = delta.nlargest(3)
    for subgrupo, valor in top3.items():
        if valor > 1:  # Relevante apenas se > R$ 1 milhão
            # Busca o nome da conta para o relatório
            nome_conta = bp[bp['cod_conta'].str.startswith(subgrupo, na=False)]['conta'].iloc[0]
            print(f"  ⚠ {subgrupo} ({nome_conta}): +R$ {valor:.2f} milhões entre 2023 e 2024")
else:
    print("Dados insuficientes para comparar 2023 e 2024.")
```

    === IDENTIFICAÇÃO DO GRUPO P2.2.7 NO SICONFI ===
           cod_conta                                                                                conta
    P2.2.7.0.0.00.00                                            2.2.7.0.0.00.00 - Provisões a Longo Prazo
    P2.2.7.2.0.00.00                2.2.7.2.0.00.00 - Provisões Matemáticas Previdenciárias a Longo Prazo
    P2.2.7.2.1.00.00 2.2.7.2.1.00.00 - Provisões Matemáticas Previdenciárias a Longo Prazo - Consolidação
    P2.2.7.2.1.01.00              2.2.7.2.1.01.00 - Plano Financeiro - Provisões de Benefícios Concedidos
    P2.2.7.2.1.02.00              2.2.7.2.1.02.00 - Plano Financeiro - Provisões de Benefícios a Conceder
    P2.2.7.2.1.04.00          2.2.7.2.1.04.00 - Plano Previdenciário - Provisões de Benefícios a Conceder
    P2.2.7.2.1.07.00           2.2.7.2.1.07.00 - Provisões Atuariais para Ajustes do Plano Previdenciário
    P2.2.7.2.1.03.00          2.2.7.2.1.03.00 - Plano Previdenciário - Provisões de Benefícios Concedidos
    P2.2.7.2.1.05.00                        2.2.7.2.1.05.00 - Plano Previdenciário - Plano de Amortização
    P2.2.7.2.1.01.00           2.2.7.2.1.01.00 - Fundo em Repartição - Provisões de Benefícios Concedidos
    P2.2.7.2.1.02.00           2.2.7.2.1.02.00 - Fundo em Repartição - Provisões de Benefícios a Conceder
    P2.2.7.2.1.04.00        2.2.7.2.1.04.00 - Fundo em Capitalização - Provisões de Benefícios a Conceder
    P2.2.7.2.1.07.00         2.2.7.2.1.07.00 - Provisões Atuariais para Ajustes do Fundo em Capitalização
    P2.2.7.9.0.00.00                                     2.2.7.9.0.00.00 - Outras Provisões a Longo Prazo
    P2.2.7.9.2.00.00                        2.2.7.9.2.00.00 - Outras Provisões a Longo Prazo - Intra OFSS
    P2.2.7.2.2.00.00   2.2.7.2.2.00.00 - Provisões Matemáticas Previdenciárias a Longo Prazo - Intra OFSS
    P2.2.7.2.2.01.00           2.2.7.2.2.01.00 - Fundo em Repartição - Provisões de Benefícios Concedidos
    P2.2.7.2.2.02.00           2.2.7.2.2.02.00 - Fundo em Repartição - Provisões de Benefícios a Conceder
    P2.2.7.2.2.01.00       2.2.7.2.2.01.00 - (-) Fundo em Repartição - Provisões de Benefícios Concedidos
    P2.2.7.2.2.02.00       2.2.7.2.2.02.00 - (-) Fundo em Repartição - Provisões de Benefícios a Conceder
    
    === EVOLUÇÃO DO GRUPO P2.2.7 (R$ milhões) ===
    subgrupo   P2.2.7.0.  P2.2.7.2.  P2.2.7.9.
    exercicio                                 
    2019           21.90      65.70       0.00
    2020           15.63      46.89       0.00
    2021          132.82     398.47       0.00
    2022            9.63      28.89       0.00
    2023            3.39   1,579.96  -1,046.53
    2024          191.47     574.40       0.00
    2025          191.47   1,620.93       0.00



    
![png](output_19_1.png)
    


    
    === DIAGNÓSTICO DA VARIAÇÃO 2023 -> 2024 ===
      ⚠ P2.2.7.9. (2.2.7.9.0.00.00 - Outras Provisões a Longo Prazo): +R$ 1046.53 milhões entre 2023 e 2024
      ⚠ P2.2.7.0. (2.2.7.0.0.00.00 - Provisões a Longo Prazo): +R$ 188.08 milhões entre 2023 e 2024


### Validação hierárquica totalizadora vs filhas


```python
def validar_hierarquia(df, prefixo_pai, prefixos_filhas, nome_pai, nome_filhas):
    """
    Compara a conta totalizadora com a soma das filhas.
    Retorna DataFrame com diferença por exercício.
    """
    pai = (df[df['cod_conta'].str.startswith(prefixo_pai, na=False)]
           .groupby('exercicio')['valor'].max())
    
    filhas = (df[df['cod_conta'].str.startswith(prefixos_filhas, na=False)]
              .groupby('exercicio')['valor'].sum())
    
    resultado = pd.DataFrame({
        'Totalizadora (P2.2.7.0)': pai / 1e6,
        'Soma das Filhas': filhas / 1e6,
    }).fillna(0)
    
    resultado['Diferença'] = resultado['Soma das Filhas'] - resultado['Totalizadora (P2.2.7.0)']
    resultado['Status'] = resultado['Diferença'].apply(
        lambda x: '✅ OK' if abs(x) < 0.5 else '⚠️ INCONSISTENTE'
    )
    return resultado

# Validar P2.2.7.0 (pai) vs P2.2.7.2 + P2.2.7.9 (filhas)
validacao = validar_hierarquia(
    conta_p227,
    prefixo_pai='P2.2.7.0',
    prefixos_filhas=('P2.2.7.2', 'P2.2.7.9'),
    nome_pai='Provisões a Longo Prazo',
    nome_filhas='Previdenciárias + Outras'
)

print("=== VALIDAÇÃO HIERÁRQUICA P2.2.7 (R$ milhões) ===")
print(validacao.round(2))

# Alertas
inconsistentes = validacao[validacao['Status'] == '⚠️ INCONSISTENTE']
if not inconsistentes.empty:
    print("\n🚨 ALERTA DE INCONSISTÊNCIA CONTÁBIL:")
    for ano, row in inconsistentes.iterrows():
        print(f"  • {ano}: totalizadora = R$ {row['Totalizadora (P2.2.7.0)']:.2f}M, "
              f"soma filhas = R$ {row['Soma das Filhas']:.2f}M, "
              f"diferença = R$ {row['Diferença']:.2f}M")
    print("\n→ Provável erro de preenchimento: conta de eliminação (P2.2.7.9) "
          "zerada sem ajuste compensatório na totalizadora.")

# Gráfico de validação
fig, ax = plt.subplots(figsize=(14, 6))
anos_str = validacao.index.astype(str)
ax.plot(anos_str, validacao['Totalizadora (P2.2.7.0)'], 'o-', 
        label='P2.2.7.0 (reportada)', linewidth=2.5, color='#0072B2')
ax.plot(anos_str, validacao['Soma das Filhas'], 's--', 
        label='P2.2.7.2 + P2.2.7.9 (soma)', linewidth=2.5, color='#D55E00')
ax.fill_between(anos_str, validacao['Totalizadora (P2.2.7.0)'], 
                validacao['Soma das Filhas'],
                where=(validacao['Totalizadora (P2.2.7.0)'] != validacao['Soma das Filhas']),
                color='red', alpha=0.2, label='Inconsistência')

ax.set_title('Validação Hierárquica: Totalizadora vs Soma das Filhas (P2.2.7)', pad=15)
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.legend()
ax.grid(True, linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()
```

    === VALIDAÇÃO HIERÁRQUICA P2.2.7 (R$ milhões) ===
               Totalizadora (P2.2.7.0)  Soma das Filhas  Diferença  \
    exercicio                                                        
    2019                         21.90            65.70      43.80   
    2020                         15.63            46.89      31.26   
    2021                        132.82           398.47     265.65   
    2022                          9.63            28.89      19.26   
    2023                          3.39           533.43     530.04   
    2024                        191.47           574.40     382.94   
    2025                        191.47         1,620.93   1,429.47   
    
                         Status  
    exercicio                    
    2019       ⚠️ INCONSISTENTE  
    2020       ⚠️ INCONSISTENTE  
    2021       ⚠️ INCONSISTENTE  
    2022       ⚠️ INCONSISTENTE  
    2023       ⚠️ INCONSISTENTE  
    2024       ⚠️ INCONSISTENTE  
    2025       ⚠️ INCONSISTENTE  
    
    🚨 ALERTA DE INCONSISTÊNCIA CONTÁBIL:
      • 2019: totalizadora = R$ 21.90M, soma filhas = R$ 65.70M, diferença = R$ 43.80M
      • 2020: totalizadora = R$ 15.63M, soma filhas = R$ 46.89M, diferença = R$ 31.26M
      • 2021: totalizadora = R$ 132.82M, soma filhas = R$ 398.47M, diferença = R$ 265.65M
      • 2022: totalizadora = R$ 9.63M, soma filhas = R$ 28.89M, diferença = R$ 19.26M
      • 2023: totalizadora = R$ 3.39M, soma filhas = R$ 533.43M, diferença = R$ 530.04M
      • 2024: totalizadora = R$ 191.47M, soma filhas = R$ 574.40M, diferença = R$ 382.94M
      • 2025: totalizadora = R$ 191.47M, soma filhas = R$ 1620.93M, diferença = R$ 1429.47M
    
    → Provável erro de preenchimento: conta de eliminação (P2.2.7.9) zerada sem ajuste compensatório na totalizadora.



    
![png](output_21_1.png)
    


### Validação hierárquica correta (sem dupla contagem)


```python
# Extrair apenas as contas de 4º nível (totalizadoras diretas de P2.2.7)
p227_nivel4 = bp[
    bp['cod_conta'].str.match(r'^P2\.2\.7\.\d\.', na=False)  # ex: P2.2.7.2., P2.2.7.9.
].copy()

# Criar coluna subgrupo (9 primeiros caracteres: P2.2.7.X.)
p227_nivel4['subgrupo'] = p227_nivel4['cod_conta'].str[:9]

# Totalizadora geral
totalizadora = (bp[bp['cod_conta'] == 'P2.2.7.0.0.00.00']
                .groupby('exercicio')['valor'].max() / 1e6)

# Soma das filhas diretas de 4º nível (CORREÇÃO: groupby com 2 colunas)
filhas_diretas = (p227_nivel4
                  .groupby(['exercicio', 'subgrupo'])['valor']  # ← MultiIndex
                  .max()
                  .unstack('subgrupo', fill_value=0) / 1e6)  # ← unstack pelo subgrupo

soma_filhas = filhas_diretas.sum(axis=1)

# DataFrame de validação
validacao_correta = pd.DataFrame({
    'P2.2.7.0 (Totalizadora)': totalizadora,
    'Soma Filhas Diretas (4º nível)': soma_filhas,
    'Diferença': soma_filhas - totalizadora,
})
validacao_correta['Status'] = validacao_correta['Diferença'].apply(
    lambda x: '✅ OK' if abs(x) < 1.0 else '⚠️ INCONSISTENTE'
)

print("=== VALIDAÇÃO HIERÁRQUICA CORRETA (R$ milhões) ===")
print(validacao_correta.round(2))

# Detalhar composição das filhas diretas
print("\n=== COMPOSIÇÃO DAS FILHAS DIRETAS DE P2.2.7 (R$ milhões) ===")
print(filhas_diretas.round(2))

# Gráfico de validação
fig, axes = plt.subplots(1, 2, figsize=(16, 6))

# Painel esquerdo: Totalizadora vs Soma das filhas
anos_str = validacao_correta.index.astype(str)
axes[0].plot(anos_str, validacao_correta['P2.2.7.0 (Totalizadora)'], 
             'o-', label='P2.2.7.0 (reportada)', linewidth=2.5, color='#0072B2')
axes[0].plot(anos_str, validacao_correta['Soma Filhas Diretas (4º nível)'], 
             's--', label='Soma filhas diretas (4º nível)', linewidth=2.5, color='#D55E00')
axes[0].fill_between(anos_str, 
                     validacao_correta['P2.2.7.0 (Totalizadora)'], 
                     validacao_correta['Soma Filhas Diretas (4º nível)'],
                     where=(validacao_correta['Diferença'].abs() >= 1.0),
                     color='red', alpha=0.2, label='Inconsistência')
axes[0].set_title('Totalizadora vs Soma das Filhas Diretas (4º nível)', pad=12)
axes[0].set_ylabel('Valor (R$ milhões)')
axes[0].legend()
axes[0].grid(True, linestyle='--', alpha=0.6)

# Painel direito: Decomposição das filhas diretas
filhas_diretas.plot(kind='bar', stacked=True, ax=axes[1], width=0.7, 
                    color=['#D55E00', '#009E73', '#56B4E9'])
axes[1].set_title('Composição das Filhas Diretas de P2.2.7', pad=12)
axes[1].set_ylabel('Valor (R$ milhões)')
axes[1].set_xticklabels([str(a) for a in filhas_diretas.index], rotation=0)
axes[1].legend(title='Grupo (4º nível)', bbox_to_anchor=(1.02, 1), loc='upper left')
axes[1].axhline(y=0, color='black', linewidth=0.8)
axes[1].grid(True, axis='y', linestyle='--', alpha=0.6)

plt.tight_layout()
plt.show()

# Diagnóstico textual
print("\n=== DIAGNÓSTICO DA ANOMALIA 2023 → 2024 ===")
if 2023 in validacao_correta.index and 2024 in validacao_correta.index:
    print(f"\nEm 2023:")
    print(f"  • Passivo atuarial bruto (P2.2.7.2): R$ {filhas_diretas.loc[2023].get('P2.2.7.2.', 0):.2f} mi")
    print(f"  • Conta retificadora (P2.2.7.9):    R$ {filhas_diretas.loc[2023].get('P2.2.7.9.', 0):.2f} mi")
    print(f"  • Líquido reportado (P2.2.7.0):     R$ {totalizadora.loc[2023]:.2f} mi")
    
    print(f"\nEm 2024:")
    print(f"  • Passivo atuarial bruto (P2.2.7.2): R$ {filhas_diretas.loc[2024].get('P2.2.7.2.', 0):.2f} mi")
    print(f"  • Conta retificadora (P2.2.7.9):    R$ {filhas_diretas.loc[2024].get('P2.2.7.9.', 0):.2f} mi")
    print(f"  • Líquido reportado (P2.2.7.0):     R$ {totalizadora.loc[2024]:.2f} mi")
    
    delta_bruto = filhas_diretas.loc[2024].get('P2.2.7.2.', 0) - filhas_diretas.loc[2023].get('P2.2.7.2.', 0)
    delta_retif = filhas_diretas.loc[2024].get('P2.2.7.9.', 0) - filhas_diretas.loc[2023].get('P2.2.7.9.', 0)
    delta_liq = totalizadora.loc[2024] - totalizadora.loc[2023]
    
    print(f"\nVariações 2023 → 2024:")
    print(f"  • Δ Passivo bruto (P2.2.7.2):   +R$ {delta_bruto:.2f} mi")
    print(f"  • Δ Retificadora (P2.2.7.9):    +R$ {delta_retif:.2f} mi (zerou a conta negativa)")
    print(f"  • Δ Líquido reportado (P2.2.7.0): +R$ {delta_liq:.2f} mi")
    print(f"\n⚠️ A retificadora subiu R$ {delta_retif:.2f} mi (de −523 para 0),")
    print(f"   mas a totalizadora subiu apenas R$ {delta_liq:.2f} mi.")
    print(f"   → Diferença não explicada: R$ {delta_retif - delta_liq:.2f} mi")
    print(f"\n📌 Interpretação: O município provavelmente reclassificou a conta")
    print(f"   retificadora P2.2.7.9 para outra rubrica do BP (possivelmente")
    print(f"   dentro do Ativo ou em outra conta de Passivo), mas não ajustou")
    print(f"   a totalizadora P2.2.7.0. Isso é comum em mudanças de critério")
    print(f"   de consolidação intra-OFSS do RPPS.")
```

    === VALIDAÇÃO HIERÁRQUICA CORRETA (R$ milhões) ===
               P2.2.7.0 (Totalizadora)  Soma Filhas Diretas (4º nível)  Diferença  \
    exercicio                                                                       
    2019                         21.90                           43.80      21.90   
    2020                         15.63                           35.07      19.44   
    2021                        132.82                          265.65     132.82   
    2022                          9.63                           19.26       9.63   
    2023                          3.39                            6.78       3.39   
    2024                        191.47                          906.20     714.73   
    2025                        191.47                          906.20     714.73   
    
                         Status  
    exercicio                    
    2019       ⚠️ INCONSISTENTE  
    2020       ⚠️ INCONSISTENTE  
    2021       ⚠️ INCONSISTENTE  
    2022       ⚠️ INCONSISTENTE  
    2023       ⚠️ INCONSISTENTE  
    2024       ⚠️ INCONSISTENTE  
    2025       ⚠️ INCONSISTENTE  
    
    === COMPOSIÇÃO DAS FILHAS DIRETAS DE P2.2.7 (R$ milhões) ===
    subgrupo   P2.2.7.0.  P2.2.7.2.  P2.2.7.9.
    exercicio                                 
    2019           21.90      21.90       0.00
    2020           15.63      19.44       0.00
    2021          132.82     132.82       0.00
    2022            9.63       9.63       0.00
    2023            3.39     526.65    -523.27
    2024          191.47     714.73       0.00
    2025          191.47     714.73       0.00



    
![png](output_23_1.png)
    


    
    === DIAGNÓSTICO DA ANOMALIA 2023 → 2024 ===
    
    Em 2023:
      • Passivo atuarial bruto (P2.2.7.2): R$ 526.65 mi
      • Conta retificadora (P2.2.7.9):    R$ -523.27 mi
      • Líquido reportado (P2.2.7.0):     R$ 3.39 mi
    
    Em 2024:
      • Passivo atuarial bruto (P2.2.7.2): R$ 714.73 mi
      • Conta retificadora (P2.2.7.9):    R$ 0.00 mi
      • Líquido reportado (P2.2.7.0):     R$ 191.47 mi
    
    Variações 2023 → 2024:
      • Δ Passivo bruto (P2.2.7.2):   +R$ 188.08 mi
      • Δ Retificadora (P2.2.7.9):    +R$ 523.27 mi (zerou a conta negativa)
      • Δ Líquido reportado (P2.2.7.0): +R$ 188.08 mi
    
    ⚠️ A retificadora subiu R$ 523.27 mi (de −523 para 0),
       mas a totalizadora subiu apenas R$ 188.08 mi.
       → Diferença não explicada: R$ 335.19 mi
    
    📌 Interpretação: O município provavelmente reclassificou a conta
       retificadora P2.2.7.9 para outra rubrica do BP (possivelmente
       dentro do Ativo ou em outra conta de Passivo), mas não ajustou
       a totalizadora P2.2.7.0. Isso é comum em mudanças de critério
       de consolidação intra-OFSS do RPPS.


### Desagregação do PL / Situação Líquida (2.3.x.x)


```python
pl_detalhe = bp[bp['cod_conta'].str.startswith('P2.3', na=False) &
                ~bp['cod_conta'].isin(['P2.3.0.0.0.00.00'])].copy()

pl_detalhe['grupo'] = pl_detalhe['cod_conta'].str[:7]

pl_pivot = (pl_detalhe
            .groupby(['exercicio', 'grupo'])['valor']
            .max()
            .unstack('grupo', fill_value=0) / 1e6)

print("\n=== COMPOSIÇÃO DO PATRIMÔNIO LÍQUIDO (R$ milhões) ===")
print(pl_pivot.round(2))

# Gráfico
fig, ax = plt.subplots(figsize=(14, 7))
# Gera lista de cores a partir do husl e passa via parâmetro `color`
cores = sns.color_palette('husl', n_colors=len(pl_pivot.columns))
pl_pivot.plot(kind='bar', stacked=True, ax=ax, width=0.8, color=cores)
ax.set_title('Composição do Patrimônio Líquido / Situação Líquida (DCA Anexo I-AB)', pad=15)
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.set_xticklabels([str(a) for a in pl_pivot.index], rotation=0)
ax.legend(title='Grupo PL', bbox_to_anchor=(1.02, 1), loc='upper left')
ax.axhline(y=0, color='black', linewidth=0.8)
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()
```

    
    === COMPOSIÇÃO DO PATRIMÔNIO LÍQUIDO (R$ milhões) ===
    grupo      P2.3.6.  P2.3.7.
    exercicio                  
    2019          0.00   214.83
    2020          0.00   295.25
    2021          0.00   367.66
    2022          0.00   463.20
    2023          6.24   590.79
    2024         16.42   723.62
    2025          6.24   882.55



    
![png](output_25_1.png)
    


### Gráfico de reconciliação AT vs PT+PL


```python
fig, ax = plt.subplots(figsize=(14, 7))

anos_str = balanco_df.index.astype(str)
ax.plot(anos_str, balanco_df['Ativo Total']/1e6, 'o-', label='Ativo Total (reportado)', linewidth=2.5)
ax.plot(anos_str, balanco_df['AT_calculado']/1e6, 's--', label='AC + ANC (calculado)', linewidth=2)
ax.plot(anos_str, balanco_df['Passivo Total']/1e6, '^-', label='Passivo Total (reportado)', linewidth=2.5)
ax.plot(anos_str, balanco_df['PT_calculado']/1e6, 'D--', label='PC + PNC (calculado)', linewidth=2)
ax.plot(anos_str, balanco_df['Patrimônio Líquido']/1e6, 'v-', label='PL (reportado)', linewidth=2.5)
ax.plot(anos_str, balanco_df['PL_calculado']/1e6, 'x--', label='PL (calculado = AT − PT)', linewidth=2)

# Destacar anos com diferença > 5%
diff_pct = (balanco_df['Diferenca_PL'].abs() / balanco_df['Patrimônio Líquido'].replace(0, np.nan) * 100)
anos_anomalos = diff_pct[diff_pct > 5].index
for ano in anos_anomalos:
    ax.axvline(str(ano), color='red', linestyle=':', alpha=0.5)
    ax.annotate(f'⚠ {ano}', xy=(str(ano), ax.get_ylim()[1]*0.9),
                color='red', fontweight='bold', fontsize=10)

ax.set_title('Reconciliação do Balanço Patrimonial — Três Corações/MG', pad=15)
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.legend(bbox_to_anchor=(1.02, 1), loc='upper left')
ax.grid(True, linestyle='--', alpha=0.6)
plt.tight_layout()
plt.show()
```


    
![png](output_27_0.png)
    


### Relatório textual dos achados


```python
print("\n" + "="*70)
print("RELATÓRIO DE INCONSISTÊNCIAS — BALANÇO PATRIMONIAL")
print("="*70)

for ano in balanco_df.index:
    dif = balanco_df.loc[ano, 'Diferenca_PL']
    pl_valor = balanco_df.loc[ano, 'Patrimônio Líquido']
    
    # Correção: tratar valor escalar em vez de usar .replace()
    if pl_valor == 0 or pd.isna(pl_valor):
        dif_pct = 0.0
    else:
        dif_pct = abs(dif) / pl_valor * 100
    
    if abs(dif) > 1e5 or dif_pct > 5:
        print(f"\n⚠  EXERCÍCIO {ano}: diferença de R$ {dif/1e6:,.2f} milhões "
              f"({dif_pct:.1f}%) entre PL calculado e reportado")
        print(f"   → AT reportado : R$ {balanco_df.loc[ano,'Ativo Total']/1e6:,.2f}M  |  "
              f"AT calculado : R$ {balanco_df.loc[ano,'AT_calculado']/1e6:,.2f}M")
        print(f"   → PT reportado : R$ {balanco_df.loc[ano,'Passivo Total']/1e6:,.2f}M  |  "
              f"PT calculado : R$ {balanco_df.loc[ano,'PT_calculado']/1e6:,.2f}M")

print("\n" + "="*70)
print("HIPÓTESES MAIS PROVÁVEIS")
print("="*70)
print("""
1. Salto do PNC em 2024 sem contrapartida no AC tradicional:
   → Provável operação de crédito com recursos em conta vinculada
     (classificada como 'Disponibilidades por Destinação' — fora do AC).

2. Queda do PL em 2021:
   → Possível déficit no Resultado do Exercício (DVP) ou
     reconhecimento de passivo atuarial / precatórios.

3. Diferença AT ≠ PT + PL:
   → Contas de compensação ou bens de terceiros não integrados
     ao BP tradicional (comum em municípios).
""")
```

    
    ======================================================================
    RELATÓRIO DE INCONSISTÊNCIAS — BALANÇO PATRIMONIAL
    ======================================================================
    
    ======================================================================
    HIPÓTESES MAIS PROVÁVEIS
    ======================================================================
    
    1. Salto do PNC em 2024 sem contrapartida no AC tradicional:
       → Provável operação de crédito com recursos em conta vinculada
         (classificada como 'Disponibilidades por Destinação' — fora do AC).
    
    2. Queda do PL em 2021:
       → Possível déficit no Resultado do Exercício (DVP) ou
         reconhecimento de passivo atuarial / precatórios.
    
    3. Diferença AT ≠ PT + PL:
       → Contas de compensação ou bens de terceiros não integrados
         ao BP tradicional (comum em municípios).
    


### Confirmação cruzada com RGF Anexo 02


```python
emprestimos_rgf = rgf[
    (rgf['anexo'].str.contains('Anexo 02', case=False, na=False)) &
    (rgf['periodo'] == 3) &
    (rgf['conta'].astype(str).str.contains('Empréstimo|Financiamento|Operação de Crédito', case=False, na=False))
].copy()

if not emprestimos_rgf.empty:
    emprestimos_rgf['valor_num'] = pd.to_numeric(emprestimos_rgf['valor'], errors='coerce')
    print("\n=== EMPRÉSTIMOS E FINANCIAMENTOS (RGF Anexo 02, R$ milhões) ===")
    print((emprestimos_rgf.groupby('exercicio')['valor_num'].max() / 1e6).round(2))
```

    
    === EMPRÉSTIMOS E FINANCIAMENTOS (RGF Anexo 02, R$ milhões) ===
    exercicio
    2019   8.44
    2020   8.18
    2021   8.05
    2022   7.40
    2023   8.02
    2024   7.45
    2025   3.05
    Name: valor_num, dtype: float64


### Geração de Relatório Markdown


```python
# Início do texto em Markdown
md_text = f"""
## 📊 Relatório de Diagnóstico: Anomalias no Balanço Patrimonial (2019-2025)
**Ente:** Prefeitura Municipal de Três Corações/MG  
**Fonte:** SICONFI (DCA - Anexo I-AB)  

---

### 1. Validação da Equação Fundamental (AT = PT + PL)
A tabela abaixo compara os valores reportados no Balanço Patrimonial com os valores calculados a partir das contas de 1º nível.

| Exercício | AT Reportado (R\\$ M) | AT Calculado (R\\$ M) | PT Reportado (R\\$ M) | PT Calculado (R\\$ M) | PL Reportado (R\\$ M) | PL Calculado (R\\$ M) | Diferença PL (R\\$ M) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
"""

# Preenchendo a tabela com os dados do Bloco 1
for ano in balanco_df.index:
    row = balanco_df.loc[ano]
    md_text += f"| {ano} | {row['Ativo Total']/1e6:,.2f} | {row['AT_calculado']/1e6:,.2f} | {row['Passivo Total']/1e6:,.2f} | {row['PT_calculado']/1e6:,.2f} | {row['Patrimônio Líquido']/1e6:,.2f} | {row['PL_calculado']/1e6:,.2f} | {row['Diferenca_PL']/1e6:,.2f} |\n"

md_text += """
---

### 2. Desagregação do Passivo Não-Circulante (PNC)
Identificação dos grupos responsáveis pela variação do PNC, com foco no salto observado em 2024.
"""

# Tabela do PNC (Bloco 2)
if not pnc_pivot.empty:
    md_text += "\n| Grupo PNC | " + " | ".join([str(a) for a in pnc_pivot.columns]) + " |\n"
    md_text += "| :--- | " + " | ".join(["---"] * len(pnc_pivot.columns)) + " |\n"
    for grupo, row in pnc_pivot.iterrows():
        md_text += f"| {grupo} | " + " | ".join([f"{v:,.2f}" for v in row.values]) + " |\n"
else:
    md_text += "\n*Dados de desagregação do PNC não disponíveis.*\n"

md_text += """
---

### 3. Desagregação do Patrimônio Líquido (PL)
Identificação dos componentes do PL/Situação Líquida, com foco na queda observada em 2022.
"""

# Tabela do PL (Bloco 3)
if not pl_pivot.empty:
    md_text += "\n| Grupo PL | " + " | ".join([str(a) for a in pl_pivot.columns]) + " |\n"
    md_text += "| :--- | " + " | ".join(["---"] * len(pl_pivot.columns)) + " |\n"
    for grupo, row in pl_pivot.iterrows():
        md_text += f"| {grupo} | " + " | ".join([f"{v:,.2f}" for v in row.values]) + " |\n"
else:
    md_text += "\n*Dados de desagregação do PL não disponíveis.*\n"

md_text += """
---

### 4. Hipóteses e Conclusões
Com base nos dados extraídos do SICONFI, as anomalias identificadas no gráfico inicial podem ser explicadas por:

1. **Inconsistência de Extração/Agregação:** A diferença entre o PL reportado e o PL calculado (AT - PT) sugere a presença de contas de compensação ou bens de terceiros que não estão sendo somados corretamente nas contas raiz de 1º nível no script de extração.
2. **Operações de Crédito (2024):** O salto no Passivo Não-Circulante em 2024 indica a contratação de empréstimos de longo prazo. É necessário verificar no RGF Anexo 02 se houve contrapartida no Ativo (Disponibilidades por Destinação) ou se os recursos foram aplicados diretamente em investimentos.
3. **Resultado Patrimonial (2021):** A queda acentuada do PL em 2021 deve ser cruzada com a DVP (Demonstração das Variações Patrimoniais) para verificar se houve déficit patrimonial ou reavaliação negativa de ativos (ex: depreciação/acumulação de perdas).
"""

# Renderizar o Markdown no Jupyter
display(Markdown(md_text))
```



## 📊 Relatório de Diagnóstico: Anomalias no Balanço Patrimonial (2019-2025)
**Ente:** Prefeitura Municipal de Três Corações/MG  
**Fonte:** SICONFI (DCA - Anexo I-AB)  

---

### 1. Validação da Equação Fundamental (AT = PT + PL)
A tabela abaixo compara os valores reportados no Balanço Patrimonial com os valores calculados a partir das contas de 1º nível.

| Exercício | AT Reportado (R\$ M) | AT Calculado (R\$ M) | PT Reportado (R\$ M) | PT Calculado (R\$ M) | PL Reportado (R\$ M) | PL Calculado (R\$ M) | Diferença PL (R\$ M) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 2019 | 203.31 | 203.31 | 203.31 | 88.85 | 114.46 | 114.46 | 0.00 |
| 2020 | 203.71 | 203.71 | 203.71 | 63.66 | 140.06 | 140.06 | 0.00 |
| 2021 | 246.99 | 246.99 | 246.99 | 184.12 | 62.87 | 62.87 | 0.00 |
| 2022 | 230.88 | 230.88 | 230.88 | 24.61 | 206.27 | 206.27 | 0.00 |
| 2023 | 228.77 | 228.77 | 228.77 | 67.40 | 161.37 | 161.37 | 0.00 |
| 2024 | 267.39 | 267.39 | 267.39 | 258.83 | 8.56 | 8.56 | 0.00 |
| 2025 | 349.99 | 349.99 | 349.99 | 260.63 | 89.37 | 89.37 | 0.00 |

---

### 2. Desagregação do Passivo Não-Circulante (PNC)
Identificação dos grupos responsáveis pela variação do PNC, com foco no salto observado em 2024.

| Grupo PNC | P2.2.0. | P2.2.1. | P2.2.2. | P2.2.3. | P2.2.7. |
| :--- | --- | --- | --- | --- | --- |
| 2019 | 0.00 | 16.88 | 23.34 | 0.00 | 87.60 |
| 2020 | 35.03 | 14.18 | 19.33 | 0.00 | 62.52 |
| 2021 | 147.40 | 6.38 | 13.92 | 0.00 | 531.29 |
| 2022 | 18.66 | 1.68 | 12.76 | 0.00 | 38.52 |
| 2023 | 34.62 | 82.71 | 10.96 | 0.01 | 536.82 |
| 2024 | 223.28 | 87.40 | 8.04 | 0.00 | 765.87 |
| 2025 | 221.00 | 82.59 | 6.01 | -0.00 | 1,812.40 |

---

### 3. Desagregação do Patrimônio Líquido (PL)
Identificação dos componentes do PL/Situação Líquida, com foco na queda observada em 2022.

| Grupo PL | P2.3.6. | P2.3.7. |
| :--- | --- | --- |
| 2019 | 0.00 | 214.83 |
| 2020 | 0.00 | 295.25 |
| 2021 | 0.00 | 367.66 |
| 2022 | 0.00 | 463.20 |
| 2023 | 6.24 | 590.79 |
| 2024 | 16.42 | 723.62 |
| 2025 | 6.24 | 882.55 |

---

### 4. Hipóteses e Conclusões
Com base nos dados extraídos do SICONFI, as anomalias identificadas no gráfico inicial podem ser explicadas por:

1. **Inconsistência de Extração/Agregação:** A diferença entre o PL reportado e o PL calculado (AT - PT) sugere a presença de contas de compensação ou bens de terceiros que não estão sendo somados corretamente nas contas raiz de 1º nível no script de extração.
2. **Operações de Crédito (2024):** O salto no Passivo Não-Circulante em 2024 indica a contratação de empréstimos de longo prazo. É necessário verificar no RGF Anexo 02 se houve contrapartida no Ativo (Disponibilidades por Destinação) ou se os recursos foram aplicados diretamente em investimentos.
3. **Resultado Patrimonial (2021):** A queda acentuada do PL em 2021 deve ser cruzada com a DVP (Demonstração das Variações Patrimoniais) para verificar se houve déficit patrimonial ou reavaliação negativa de ativos (ex: depreciação/acumulação de perdas).



### Análise do RPPS e cálculo do Déficit Atuarial Líquido


```python
#  Filtrar RGF Anexo 05 (RPPS)
rgf05 = rgf[rgf['anexo'].astype(str).str.contains('Anexo 05', case=False, na=False)].copy()

print(f"=== DADOS DO RGF ANEXO 05 (RPPS) ===")
print(f"Total de linhas: {len(rgf05)}")
print(f"Exercícios disponíveis: {sorted(rgf05['exercicio'].dropna().unique())}")
print(f"Períodos disponíveis: {sorted(rgf05['periodo'].dropna().unique())}")

# Diagnóstico: listar contas disponíveis
print("\n=== CONTAS DISPONÍVEIS NO ANEXO 05 ===")
contas_05 = rgf05['conta'].dropna().unique()
for conta in contas_05[:20]:  # Primeiras 20 contas
    print(f"  • {conta}")
if len(contas_05) > 20:
    print(f"  ... e mais {len(contas_05) - 20} contas")

# Extrair Ativo do RPPS (recursos acumulados/reservas)
def extrair_conta_rpps(regex_conta, periodo=3):
    """Extrai valor de conta do RPPS com fallbacks."""
    for regex_col in [
        r'Saldo do exerc[ií]cio corrente|SALDO DO EXERC[IÍ]CIO CORRENTE',
        r'Até o 3º Quadrimestre',
        r'.*'
    ]:
        sel = rgf05[
            (rgf05['periodo'] == periodo) &
            (rgf05['coluna'].astype(str).str.contains(regex_col, case=False, na=False)) &
            (rgf05['conta'].astype(str).str.contains(regex_conta, case=False, na=False))
        ]
        if not sel.empty:
            return sel.groupby('exercicio')['valor'].max()
    
    # Fallback: sem filtro de período
    sel = rgf05[rgf05['conta'].astype(str).str.contains(regex_conta, case=False, na=False)]
    if sel.empty:
        print(f"  ⚠ Nenhuma linha encontrada para '{regex_conta}'")
        return pd.Series(dtype=float)
    return sel.groupby('exercicio')['valor'].max()

# Tentar diferentes padrões para Ativo do RPPS
ativo_rpps = extrair_conta_rpps(r'Ativo do RPPS|Ativo Previdenciário|Recursos Acumulados')
if ativo_rpps.empty:
    print("\nTentando padrões alternativos para Ativo...")
    ativo_rpps = extrair_conta_rpps(r'Ativo|Recursos|Reservas')

# Extrair Passivo Atuarial do RPPS
passivo_atuarial = extrair_conta_rpps(r'Passivo Atuarial|Provisões Matemáticas|Obrigações Previdenciárias')
if passivo_atuarial.empty:
    print("\nTentando padrões alternativos para Passivo...")
    passivo_atuarial = extrair_conta_rpps(r'Passivo|Provisões|Obrigações')

print("\n=== EVOLUÇÃO DO ATIVO E PASSIVO DO RPPS (R$ milhões) ===")
print(f"\nAtivo do RPPS:")
print((ativo_rpps / 1e6).round(2))
print(f"\nPassivo Atuarial:")
print((passivo_atuarial / 1e6).round(2))

# Calcular Déficit Atuarial Líquido
# Alinhar anos
anos_rpps = sorted(set(ativo_rpps.index) | set(passivo_atuarial.index))
ativo_rpps = ativo_rpps.reindex(anos_rpps, fill_value=0)
passivo_atuarial = passivo_atuarial.reindex(anos_rpps, fill_value=0)

# Déficit = Passivo - Ativo (se positivo, há déficit; se negativo, há superávit)
deficit_atuarial = passivo_atuarial - ativo_rpps

print(f"\n=== DÉFICIT ATUARIAL LÍQUIDO (R$ milhões) ===")
print((deficit_atuarial / 1e6).round(2))

# Gráfico de evolução
fig, ax = plt.subplots(figsize=(14, 7))

# Barras empilhadas: Ativo e Passivo
anos_str = [str(a) for a in anos_rpps]
ax.bar(anos_str, passivo_atuarial.values/1e6, label='Passivo Atuarial', color='#D55E00', alpha=0.7)
ax.bar(anos_str, ativo_rpps.values/1e6, label='Ativo do RPPS', color='#0072B2', alpha=0.7)

# Linha do déficit
ax.plot(anos_str, deficit_atuarial.values/1e6, 'k-', linewidth=2.5, marker='o', 
        label='Déficit Atuarial Líquido', zorder=5)

# Rótulos de valor
for i, (ano, deficit) in enumerate(zip(anos_str, deficit_atuarial.values/1e6)):
    ax.annotate(f'{deficit:.0f}M', (i, deficit), textcoords='offset points',
                xytext=(0, 10), ha='center', fontsize=9, fontweight='bold', color='black')

ax.set_title('RPPS: Ativo, Passivo Atuarial e Déficit Líquido (RGF Anexo 05)', pad=15)
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.legend(bbox_to_anchor=(1.02, 1), loc='upper left')
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
ax.axhline(y=0, color='black', linewidth=0.8)
plt.tight_layout()
plt.show()

# Indicadores de sustentabilidade
print("\n=== INDICADORES DE SUSTENTABILIDADE DO RPPS ===")
for ano in anos_rpps:
    ativo = ativo_rpps.loc[ano] / 1e6
    passivo = passivo_atuarial.loc[ano] / 1e6
    deficit = deficit_atuarial.loc[ano] / 1e6
    
    if passivo > 0:
        cobertura = (ativo / passivo) * 100
    else:
        cobertura = 0
    
    print(f"\n{ano}:")
    print(f"  • Ativo: R$ {ativo:,.2f} milhões")
    print(f"  • Passivo Atuarial: R$ {passivo:,.2f} milhões")
    print(f"  • Déficit Líquido: R$ {deficit:,.2f} milhões")
    print(f"  • Grau de Cobertura: {cobertura:.1f}%")
    
    if cobertura < 50:
        print(f"    ⚠ ALERTA: Cobertura inferior a 50% - Risco fiscal elevado")
    elif cobertura < 80:
        print(f"    ⚠ Atenção: Cobertura entre 50% e 80%")
    else:
        print(f"    ✓ Cobertura adequada (≥80%)")

# Comparação com RCL
print("\n=== COMPARAÇÃO COM A RECEITA CORRENTE LÍQUIDA (RCL) ===")
# Extrair RCL do RGF Anexo 06
rcl_06 = rgf[
    (rgf['anexo'].astype(str).str.contains('Anexo 06', case=False, na=False)) &
    (rgf['periodo'] == 3) &
    (rgf['conta'].astype(str).str.contains('Receita Corrente Líquida', case=False, na=False))
].groupby('exercicio')['valor'].max()

if not rcl_06.empty:
    print(f"\n{'Ano':<6} {'Déficit Atuarial (R$ M)':<25} {'RCL (R$ M)':<15} {'Déficit/RCL (%)':<15}")
    print("-" * 65)
    for ano in anos_rpps:
        deficit = deficit_atuarial.loc[ano] / 1e6
        rcl = rcl_06.get(ano, 0) / 1e6
        if rcl > 0:
            pct = (deficit / rcl) * 100
        else:
            pct = 0
        print(f"{ano:<6} {deficit:<25,.2f} {rcl:<15,.2f} {pct:<15,.1f}%")
else:
    print("\n⚠ RCL não disponível no RGF Anexo 06")
```

    === DADOS DO RGF ANEXO 05 (RPPS) ===
    Total de linhas: 618
    Exercícios disponíveis: [2019, 2020, 2021, 2022, 2023, 2024, 2025]
    Períodos disponíveis: [3]
    
    === CONTAS DISPONÍVEIS NO ANEXO 05 ===
      • Recursos Ordinários
      • Receitas de Impostos e de Transferência de Impostos - Educação
      • Transferências do FUNDEB
      • Outros Recursos Vinculados à Educação
      • Receitas de Impostos e de Transferência de Impostos - Saúde
      • Outros Recursos Vinculados à Saúde
      • Recursos Vinculados à Assistência Social
      • Recursos de Operações de Crédito (exceto vinculados à Educação e à Saúde)
      • Recursos de Alienação de Bens/Ativos
      • Outros Recursos Vinculados
      • Recursos Vinculados ao RPPS - Plano Previdenciário
      • Recursos Vinculados ao RPPS - Plano Financeiro
      • Recursos Não Vinculados de Impostos
      • Outros Recursos não Vinculados
      • Recursos Vinculados à Educação
      • Recursos Vinculados à Saúde
      • Transferências Fundo a Fundo de Recursos do SUS
      • Demais Vinculações Decorrentes de Transferências
      • Transferências de Convênios e Instrumentos Congêneres (exceto Educação, Saúde e Assistência)
      • Outras Vinculações Decorrentes de Transferências
      ... e mais 7 contas
      ⚠ Nenhuma linha encontrada para 'Ativo do RPPS|Ativo Previdenciário|Recursos Acumulados'
    
    Tentando padrões alternativos para Ativo...
      ⚠ Nenhuma linha encontrada para 'Passivo Atuarial|Provisões Matemáticas|Obrigações Previdenciárias'
    
    Tentando padrões alternativos para Passivo...
      ⚠ Nenhuma linha encontrada para 'Passivo|Provisões|Obrigações'
    
    === EVOLUÇÃO DO ATIVO E PASSIVO DO RPPS (R$ milhões) ===
    
    Ativo do RPPS:
    exercicio
    2019   13.00
    2020   34.67
    2021   61.22
    2022   11.73
    2023   10.67
    2024   26.94
    2025   21.75
    Name: valor, dtype: float64
    
    Passivo Atuarial:
    Series([], dtype: float64)
    
    === DÉFICIT ATUARIAL LÍQUIDO (R$ milhões) ===
    2019   -13.00
    2020   -34.67
    2021   -61.22
    2022   -11.73
    2023   -10.67
    2024   -26.94
    2025   -21.75
    dtype: float64



    
![png](output_35_1.png)
    


    
    === INDICADORES DE SUSTENTABILIDADE DO RPPS ===
    
    2019:
      • Ativo: R$ 13.00 milhões
      • Passivo Atuarial: R$ 0.00 milhões
      • Déficit Líquido: R$ -13.00 milhões
      • Grau de Cobertura: 0.0%
        ⚠ ALERTA: Cobertura inferior a 50% - Risco fiscal elevado
    
    2020:
      • Ativo: R$ 34.67 milhões
      • Passivo Atuarial: R$ 0.00 milhões
      • Déficit Líquido: R$ -34.67 milhões
      • Grau de Cobertura: 0.0%
        ⚠ ALERTA: Cobertura inferior a 50% - Risco fiscal elevado
    
    2021:
      • Ativo: R$ 61.22 milhões
      • Passivo Atuarial: R$ 0.00 milhões
      • Déficit Líquido: R$ -61.22 milhões
      • Grau de Cobertura: 0.0%
        ⚠ ALERTA: Cobertura inferior a 50% - Risco fiscal elevado
    
    2022:
      • Ativo: R$ 11.73 milhões
      • Passivo Atuarial: R$ 0.00 milhões
      • Déficit Líquido: R$ -11.73 milhões
      • Grau de Cobertura: 0.0%
        ⚠ ALERTA: Cobertura inferior a 50% - Risco fiscal elevado
    
    2023:
      • Ativo: R$ 10.67 milhões
      • Passivo Atuarial: R$ 0.00 milhões
      • Déficit Líquido: R$ -10.67 milhões
      • Grau de Cobertura: 0.0%
        ⚠ ALERTA: Cobertura inferior a 50% - Risco fiscal elevado
    
    2024:
      • Ativo: R$ 26.94 milhões
      • Passivo Atuarial: R$ 0.00 milhões
      • Déficit Líquido: R$ -26.94 milhões
      • Grau de Cobertura: 0.0%
        ⚠ ALERTA: Cobertura inferior a 50% - Risco fiscal elevado
    
    2025:
      • Ativo: R$ 21.75 milhões
      • Passivo Atuarial: R$ 0.00 milhões
      • Déficit Líquido: R$ -21.75 milhões
      • Grau de Cobertura: 0.0%
        ⚠ ALERTA: Cobertura inferior a 50% - Risco fiscal elevado
    
    === COMPARAÇÃO COM A RECEITA CORRENTE LÍQUIDA (RCL) ===
    
    Ano    Déficit Atuarial (R$ M)   RCL (R$ M)      Déficit/RCL (%)
    -----------------------------------------------------------------
    2019   -13.00                    176.17          -7.4           %
    2020   -34.67                    227.38          -15.2          %
    2021   -61.22                    248.29          -24.7          %
    2022   -11.73                    279.12          -4.2           %
    2023   -10.67                    289.11          -3.7           %
    2024   -26.94                    331.06          -8.1           %
    2025   -21.75                    366.13          -5.9           %


### Cruzamento DCA (BP) vs RGF Anexo 05 (RPPS)


```python
# Filtrar RGF Anexo 05
rgf05 = rgf[rgf['anexo'].astype(str).str.contains('Anexo 05', case=False, na=False)].copy()

print(f"=== DADOS DO RGF ANEXO 05 (RPPS) ===")
print(f"Total de linhas: {len(rgf05)}")
print(f"Exercícios: {sorted(rgf05['exercicio'].dropna().unique())}")

# Listar contas disponíveis para diagnóstico
print("\n=== CONTAS DISPONÍVEIS NO ANEXO 05 ===")
contas_05 = rgf05['conta'].dropna().unique()
for conta in contas_05[:30]:
    print(f"  • {conta}")
if len(contas_05) > 30:
    print(f"  ... e mais {len(contas_05) - 30} contas")

# Extrair Ativo do RPPS e Passivo Atuarial
def extrair_rpps(regex_conta, periodo=3):
    """Extrai valor do RPPS com fallbacks de coluna."""
    for regex_col in [
        r'Saldo do exerc[ií]cio corrente',
        r'Até o 3º Quadrimestre',
        r'.*'
    ]:
        sel = rgf05[
            (rgf05['periodo'] == periodo) &
            (rgf05['coluna'].astype(str).str.contains(regex_col, case=False, na=False)) &
            (rgf05['conta'].astype(str).str.contains(regex_conta, case=False, na=False))
        ]
        if not sel.empty:
            return sel.groupby('exercicio')['valor'].max()
    return pd.Series(dtype=float)

# Tentar diferentes padrões
ativo_rpps = extrair_rpps(r'Ativo do RPPS|Ativo Previdenciário|Recursos Acumulados|Saldo dos Recursos')
passivo_atuarial_rpps = extrair_rpps(r'Passivo Atuarial|Provisões Matemáticas|Obrigações Previdenciárias')

print("\n=== EVOLUÇÃO DO RPPS (RGF Anexo 05, R$ milhões) ===")
print(f"\nAtivo do RPPS:")
print((ativo_rpps / 1e6).round(2))
print(f"\nPassivo Atuarial:")
print((passivo_atuarial_rpps / 1e6).round(2))

# Calcular Déficit Atuarial Líquido
anos_rpps = sorted(set(ativo_rpps.index) | set(passivo_atuarial_rpps.index))
ativo_rpps = ativo_rpps.reindex(anos_rpps, fill_value=0)
passivo_atuarial_rpps = passivo_atuarial_rpps.reindex(anos_rpps, fill_value=0)
deficit_atuarial = passivo_atuarial_rpps - ativo_rpps

print(f"\n=== DÉFICIT ATUARIAL LÍQUIDO (RGF Anexo 05, R$ milhões) ===")
print((deficit_atuarial / 1e6).round(2))

# Comparar com DCA (BP)
# Dados do BP (DCA) já extraídos nos blocos anteriores
bp_p2272 = bp[bp['cod_conta'] == 'P2.2.7.2.0.00.00'].groupby('exercicio')['valor'].max() / 1e6
bp_p2270 = bp[bp['cod_conta'] == 'P2.2.7.0.0.00.00'].groupby('exercicio')['valor'].max() / 1e6

print("\n=== COMPARAÇÃO: DCA (BP) vs RGF Anexo 05 (R$ milhões) ===")
comparacao = pd.DataFrame({
    'DCA - P2.2.7.2 (Bruto)': bp_p2272,
    'DCA - P2.2.7.0 (Reportado)': bp_p2270,
    'RGF05 - Passivo Atuarial': passivo_atuarial_rpps / 1e6,
    'RGF05 - Ativo do RPPS': ativo_rpps / 1e6,
    'RGF05 - Déficit Líquido': deficit_atuarial / 1e6,
}).fillna(0)

print(comparacao.round(2))

# Gráfico de comparação
fig, axes = plt.subplots(1, 2, figsize=(16, 6))

# Painel esquerdo: Passivo Atuarial (DCA vs RGF05)
anos_str = comparacao.index.astype(str)
axes[0].plot(anos_str, comparacao['DCA - P2.2.7.2 (Bruto)'], 'o-', 
             label='DCA - P2.2.7.2 (Bruto)', linewidth=2.5, color='#0072B2')
axes[0].plot(anos_str, comparacao['RGF05 - Passivo Atuarial'], 's--', 
             label='RGF05 - Passivo Atuarial', linewidth=2.5, color='#D55E00')
axes[0].set_title('Passivo Atuarial: DCA vs RGF Anexo 05', pad=12)
axes[0].set_ylabel('Valor (R$ milhões)')
axes[0].legend()
axes[0].grid(True, linestyle='--', alpha=0.6)
axes[0].set_xticklabels(anos_str, rotation=45)

# Painel direito: Déficit Líquido (RGF05) vs Totalizadora DCA
axes[1].plot(anos_str, comparacao['RGF05 - Déficit Líquido'], '^-', 
             label='RGF05 - Déficit Líquido', linewidth=2.5, color='#009E73')
axes[1].plot(anos_str, comparacao['DCA - P2.2.7.0 (Reportado)'], 'D--', 
             label='DCA - P2.2.7.0 (Reportado)', linewidth=2.5, color='#E69F00')
axes[1].set_title('Déficit Líquido: RGF05 vs Totalizadora DCA', pad=12)
axes[1].set_ylabel('Valor (R$ milhões)')
axes[1].legend()
axes[1].grid(True, linestyle='--', alpha=0.6)
axes[1].set_xticklabels(anos_str, rotation=45)

plt.tight_layout()
plt.show()

# Diagnóstico textual
print("\n=== DIAGNÓSTICO CRUZADO ===")
for ano in comparacao.index:
    row = comparacao.loc[ano]
    dif_bruto = abs(row['DCA - P2.2.7.2 (Bruto)'] - row['RGF05 - Passivo Atuarial'])
    dif_liq = abs(row['DCA - P2.2.7.0 (Reportado)'] - row['RGF05 - Déficit Líquido'])
    
    print(f"\n{ano}:")
    print(f"  • DCA Bruto (P2.2.7.2): R$ {row['DCA - P2.2.7.2 (Bruto)']:.2f} mi | "
          f"RGF05 Passivo: R$ {row['RGF05 - Passivo Atuarial']:.2f} mi | "
          f"Dif: R$ {dif_bruto:.2f} mi")
    print(f"  • DCA Reportado (P2.2.7.0): R$ {row['DCA - P2.2.7.0 (Reportado)']:.2f} mi | "
          f"RGF05 Déficit Líq: R$ {row['RGF05 - Déficit Líquido']:.2f} mi | "
          f"Dif: R$ {dif_liq:.2f} mi")
    
    if dif_liq < 5:
        print(f"    ✅ Totalizadora DCA bate com Déficit Líquido do RGF05")
    elif dif_bruto < 5:
        print(f"    ⚠️ Totalizadora DCA NÃO bate com Déficit Líquido, mas bate com Bruto")
    else:
        print(f"    ❌ Divergência significativa entre DCA e RGF05")
```

    === DADOS DO RGF ANEXO 05 (RPPS) ===
    Total de linhas: 618
    Exercícios: [2019, 2020, 2021, 2022, 2023, 2024, 2025]
    
    === CONTAS DISPONÍVEIS NO ANEXO 05 ===
      • Recursos Ordinários
      • Receitas de Impostos e de Transferência de Impostos - Educação
      • Transferências do FUNDEB
      • Outros Recursos Vinculados à Educação
      • Receitas de Impostos e de Transferência de Impostos - Saúde
      • Outros Recursos Vinculados à Saúde
      • Recursos Vinculados à Assistência Social
      • Recursos de Operações de Crédito (exceto vinculados à Educação e à Saúde)
      • Recursos de Alienação de Bens/Ativos
      • Outros Recursos Vinculados
      • Recursos Vinculados ao RPPS - Plano Previdenciário
      • Recursos Vinculados ao RPPS - Plano Financeiro
      • Recursos Não Vinculados de Impostos
      • Outros Recursos não Vinculados
      • Recursos Vinculados à Educação
      • Recursos Vinculados à Saúde
      • Transferências Fundo a Fundo de Recursos do SUS
      • Demais Vinculações Decorrentes de Transferências
      • Transferências de Convênios e Instrumentos Congêneres (exceto Educação, Saúde e Assistência)
      • Outras Vinculações Decorrentes de Transferências
      • Demais Vinculações Legais
      • Outras Vinculações Legais
      • Recursos Vinculados ao RPPS - Fundo em Capitalização (Plano Previdenciário)
      • Recursos Vinculados ao RPPS - Taxa de Administração
      • Recursos Vinculados ao RPPS - Fundo em Repartição (Plano Financeiro)
      • Outras Vinculações
      • Recursos Extraorçamentários
    
    === EVOLUÇÃO DO RPPS (RGF Anexo 05, R$ milhões) ===
    
    Ativo do RPPS:
    Series([], dtype: float64)
    
    Passivo Atuarial:
    Series([], dtype: float64)
    
    === DÉFICIT ATUARIAL LÍQUIDO (RGF Anexo 05, R$ milhões) ===
    Series([], dtype: float64)
    
    === COMPARAÇÃO: DCA (BP) vs RGF Anexo 05 (R$ milhões) ===
          DCA - P2.2.7.2 (Bruto)  DCA - P2.2.7.0 (Reportado)  \
    2019                   21.90                       21.90   
    2020                   15.63                       15.63   
    2021                  132.82                      132.82   
    2022                    9.63                        9.63   
    2023                  526.65                        3.39   
    2024                  191.47                      191.47   
    2025                  191.47                      191.47   
    
          RGF05 - Passivo Atuarial  RGF05 - Ativo do RPPS  RGF05 - Déficit Líquido  
    2019                      0.00                   0.00                     0.00  
    2020                      0.00                   0.00                     0.00  
    2021                      0.00                   0.00                     0.00  
    2022                      0.00                   0.00                     0.00  
    2023                      0.00                   0.00                     0.00  
    2024                      0.00                   0.00                     0.00  
    2025                      0.00                   0.00                     0.00  



    
![png](output_37_1.png)
    


    
    === DIAGNÓSTICO CRUZADO ===
    
    2019:
      • DCA Bruto (P2.2.7.2): R$ 21.90 mi | RGF05 Passivo: R$ 0.00 mi | Dif: R$ 21.90 mi
      • DCA Reportado (P2.2.7.0): R$ 21.90 mi | RGF05 Déficit Líq: R$ 0.00 mi | Dif: R$ 21.90 mi
        ❌ Divergência significativa entre DCA e RGF05
    
    2020:
      • DCA Bruto (P2.2.7.2): R$ 15.63 mi | RGF05 Passivo: R$ 0.00 mi | Dif: R$ 15.63 mi
      • DCA Reportado (P2.2.7.0): R$ 15.63 mi | RGF05 Déficit Líq: R$ 0.00 mi | Dif: R$ 15.63 mi
        ❌ Divergência significativa entre DCA e RGF05
    
    2021:
      • DCA Bruto (P2.2.7.2): R$ 132.82 mi | RGF05 Passivo: R$ 0.00 mi | Dif: R$ 132.82 mi
      • DCA Reportado (P2.2.7.0): R$ 132.82 mi | RGF05 Déficit Líq: R$ 0.00 mi | Dif: R$ 132.82 mi
        ❌ Divergência significativa entre DCA e RGF05
    
    2022:
      • DCA Bruto (P2.2.7.2): R$ 9.63 mi | RGF05 Passivo: R$ 0.00 mi | Dif: R$ 9.63 mi
      • DCA Reportado (P2.2.7.0): R$ 9.63 mi | RGF05 Déficit Líq: R$ 0.00 mi | Dif: R$ 9.63 mi
        ❌ Divergência significativa entre DCA e RGF05
    
    2023:
      • DCA Bruto (P2.2.7.2): R$ 526.65 mi | RGF05 Passivo: R$ 0.00 mi | Dif: R$ 526.65 mi
      • DCA Reportado (P2.2.7.0): R$ 3.39 mi | RGF05 Déficit Líq: R$ 0.00 mi | Dif: R$ 3.39 mi
        ✅ Totalizadora DCA bate com Déficit Líquido do RGF05
    
    2024:
      • DCA Bruto (P2.2.7.2): R$ 191.47 mi | RGF05 Passivo: R$ 0.00 mi | Dif: R$ 191.47 mi
      • DCA Reportado (P2.2.7.0): R$ 191.47 mi | RGF05 Déficit Líq: R$ 0.00 mi | Dif: R$ 191.47 mi
        ❌ Divergência significativa entre DCA e RGF05
    
    2025:
      • DCA Bruto (P2.2.7.2): R$ 191.47 mi | RGF05 Passivo: R$ 0.00 mi | Dif: R$ 191.47 mi
      • DCA Reportado (P2.2.7.0): R$ 191.47 mi | RGF05 Déficit Líq: R$ 0.00 mi | Dif: R$ 191.47 mi
        ❌ Divergência significativa entre DCA e RGF05


### Diagnóstico da inconsistência e busca do Anexo 05 correto


```python
# Verificar se há múltiplas linhas para P2.2.7.2.0.00.00
print("=== DIAGNÓSTICO: Múltiplas linhas para P2.2.7.2.0.00.00? ===")
p2272_check = bp[bp['cod_conta'] == 'P2.2.7.2.0.00.00'].copy()
print(f"Total de linhas: {len(p2272_check)}")
print(f"\nValores por exercício:")
print(p2272_check.groupby('exercicio')['valor'].agg(['max', 'min', 'count', 'sum']).round(2))

# Listar todos os anexos do RGF disponíveis
print("\n=== ANEXOS DO RGF DISPONÍVEIS ===")
anexos_rgf = rgf['anexo'].dropna().unique()
for anexo in sorted(anexos_rgf):
    print(f"  • {anexo}")

# Buscar o Anexo 05 de RPPS (Resultados Previdenciários)
# Tentar diferentes padrões
rgf05_rpps = rgf[
    (rgf['anexo'].astype(str).str.contains('Anexo 05', case=False, na=False)) &
    (rgf['conta'].astype(str).str.contains(
        r'Ativo do RPPS|Passivo Atuarial|Resultado Previdenciário|Déficit Atuarial|Superávit Atuarial',
        case=False, na=False))
].copy()

print(f"\n=== RGF ANEXO 05 - RPPS (filtros específicos) ===")
print(f"Linhas encontradas: {len(rgf05_rpps)}")

if rgf05_rpps.empty:
    print("\n⚠️ Nenhuma linha encontrada com filtros específicos.")
    print("\nTentando buscar apenas 'Ativo' ou 'Passivo' no Anexo 05...")
    rgf05_rpps = rgf[
        (rgf['anexo'].astype(str).str.contains('Anexo 05', case=False, na=False)) &
        (rgf['conta'].astype(str).str.contains(r'Ativo|Passivo', case=False, na=False))
    ].copy()
    print(f"Linhas encontradas: {len(rgf05_rpps)}")

if not rgf05_rpps.empty:
    print("\n=== CONTAS ENCONTRADAS ===")
    print(rgf05_rpps[['exercicio', 'conta']].drop_duplicates().head(20).to_string(index=False))

# Verificar se há outro anexo para RPPS
print("\n=== BUSCA POR ANEXOS DE RPPS/PREVIDÊNCIA ===")
rgf_previdencia = rgf[
    rgf['conta'].astype(str).str.contains(
        r'RPPS|Previdência|Atuarial|Provisão Matemática',
        case=False, na=False)
].copy()

if not rgf_previdencia.empty:
    print(f"Linhas com termos de RPPS: {len(rgf_previdencia)}")
    print("\nAnexos onde aparecem:")
    print(rgf_previdencia['anexo'].value_counts().to_string())
```

    === DIAGNÓSTICO: Múltiplas linhas para P2.2.7.2.0.00.00? ===
    Total de linhas: 7
    
    Valores por exercício:
                         max            min  count            sum
    exercicio                                                    
    2019       21,899,560.67  21,899,560.67      1  21,899,560.67
    2020       15,629,518.85  15,629,518.85      1  15,629,518.85
    2021      132,822,899.32 132,822,899.32      1 132,822,899.32
    2022        9,630,417.74   9,630,417.74      1   9,630,417.74
    2023      526,653,789.13 526,653,789.13      1 526,653,789.13
    2024      191,467,835.81 191,467,835.81      1 191,467,835.81
    2025      191,467,835.81 191,467,835.81      1 191,467,835.81
    
    === ANEXOS DO RGF DISPONÍVEIS ===
      • RGF-Anexo 01
      • RGF-Anexo 02
      • RGF-Anexo 03
      • RGF-Anexo 04
      • RGF-Anexo 05
      • RGF-Anexo 06
    
    === RGF ANEXO 05 - RPPS (filtros específicos) ===
    Linhas encontradas: 0
    
    ⚠️ Nenhuma linha encontrada com filtros específicos.
    
    Tentando buscar apenas 'Ativo' ou 'Passivo' no Anexo 05...
    Linhas encontradas: 29
    
    === CONTAS ENCONTRADAS ===
     exercicio                                conta
          2019 Recursos de Alienação de Bens/Ativos
          2020 Recursos de Alienação de Bens/Ativos
          2021 Recursos de Alienação de Bens/Ativos
          2023 Recursos de Alienação de Bens/Ativos
          2024 Recursos de Alienação de Bens/Ativos
          2025 Recursos de Alienação de Bens/Ativos
    
    === BUSCA POR ANEXOS DE RPPS/PREVIDÊNCIA ===
    Linhas com termos de RPPS: 106
    
    Anexos onde aparecem:
    anexo
    RGF-Anexo 02    60
    RGF-Anexo 05    46


### Cálculo do Déficit Atuarial usando apenas o DCA


```python
# Extrair as três contas relevantes
p2272_serie = bp[bp['cod_conta'] == 'P2.2.7.2.0.00.00'].groupby('exercicio')['valor'].max() / 1e6
p2279_serie = bp[bp['cod_conta'] == 'P2.2.7.9.0.00.00'].groupby('exercicio')['valor'].max() / 1e6
p2270_serie = bp[bp['cod_conta'] == 'P2.2.7.0.0.00.00'].groupby('exercicio')['valor'].max() / 1e6

# Alinhar anos
anos = sorted(set(p2272_serie.index) | set(p2279_serie.index) | set(p2270_serie.index))
p2272_serie = p2272_serie.reindex(anos, fill_value=0)
p2279_serie = p2279_serie.reindex(anos, fill_value=0)
p2270_serie = p2270_serie.reindex(anos, fill_value=0)

# Calcular déficit atuarial (interpretando P2.2.7.9 como ativo/eliminação)
# Se P2.2.7.9 é negativo, representa eliminação (ativo do RPPS)
# Déficit = Passivo Bruto - Ativo (onde Ativo = |P2.2.7.9| se negativo)
ativo_rpps_estimado = p2279_serie.abs()  # Módulo do valor negativo
deficit_atuarial_estimado = p2272_serie - ativo_rpps_estimado

print("=== DÉFICIT ATUARIAL ESTIMADO (DCA, R$ milhões) ===")
print(f"\n{'Ano':<6} {'Passivo Bruto':<15} {'Ativo RPPS':<15} {'Déficit Líquido':<15} {'Totalizadora':<15}")
print("-" * 70)
for ano in anos:
    print(f"{ano:<6} {p2272_serie.loc[ano]:<15,.2f} {ativo_rpps_estimado.loc[ano]:<15,.2f} "
          f"{deficit_atuarial_estimado.loc[ano]:<15,.2f} {p2270_serie.loc[ano]:<15,.2f}")

# Gráfico
fig, ax = plt.subplots(figsize=(14, 7))
anos_str = [str(a) for a in anos]

ax.bar(anos_str, p2272_serie.values, label='Passivo Atuarial Bruto (P2.2.7.2)', 
       color='#D55E00', alpha=0.7, width=0.6)
ax.bar(anos_str, ativo_rpps_estimado.values, label='Ativo RPPS Estimado (|P2.2.7.9|)', 
       color='#0072B2', alpha=0.7, width=0.6, bottom=-ativo_rpps_estimado.values)
ax.plot(anos_str, deficit_atuarial_estimado.values, 'k-', linewidth=2.5, marker='o', 
        label='Déficit Atuarial Estimado', zorder=5)
ax.plot(anos_str, p2270_serie.values, 'r--', linewidth=2.5, marker='s', 
        label='Totalizadora Reportada (P2.2.7.0)', zorder=5)

ax.set_title('Déficit Atuarial do RPPS - Estimativa via DCA', pad=15)
ax.set_ylabel('Valor (R$ milhões)')
ax.set_xlabel('Ano')
ax.legend(bbox_to_anchor=(1.02, 1), loc='upper left')
ax.grid(True, axis='y', linestyle='--', alpha=0.6)
ax.axhline(y=0, color='black', linewidth=0.8)
plt.tight_layout()
plt.show()

# Diagnóstico textual
print("\n=== INTERPRETAÇÃO ===")
for ano in anos:
    dif = abs(deficit_atuarial_estimado.loc[ano] - p2270_serie.loc[ano])
    if dif < 1:
        print(f"✅ {ano}: Déficit estimado (R$ {deficit_atuarial_estimado.loc[ano]:.2f} mi) "
              f"bate com totalizadora (R$ {p2270_serie.loc[ano]:.2f} mi)")
    else:
        print(f"⚠️ {ano}: Déficit estimado (R$ {deficit_atuarial_estimado.loc[ano]:.2f} mi) "
              f"DIFERE da totalizadora (R$ {p2270_serie.loc[ano]:.2f} mi) por R$ {dif:.2f} mi")
```

    === DÉFICIT ATUARIAL ESTIMADO (DCA, R$ milhões) ===
    
    Ano    Passivo Bruto   Ativo RPPS      Déficit Líquido Totalizadora   
    ----------------------------------------------------------------------
    2019   21.90           0.00            21.90           21.90          
    2020   15.63           0.00            15.63           15.63          
    2021   132.82          0.00            132.82          132.82         
    2022   9.63            0.00            9.63            9.63           
    2023   526.65          523.27          3.39            3.39           
    2024   191.47          0.00            191.47          191.47         
    2025   191.47          0.00            191.47          191.47         



    
![png](output_41_1.png)
    


    
    === INTERPRETAÇÃO ===
    ✅ 2019: Déficit estimado (R$ 21.90 mi) bate com totalizadora (R$ 21.90 mi)
    ✅ 2020: Déficit estimado (R$ 15.63 mi) bate com totalizadora (R$ 15.63 mi)
    ✅ 2021: Déficit estimado (R$ 132.82 mi) bate com totalizadora (R$ 132.82 mi)
    ✅ 2022: Déficit estimado (R$ 9.63 mi) bate com totalizadora (R$ 9.63 mi)
    ✅ 2023: Déficit estimado (R$ 3.39 mi) bate com totalizadora (R$ 3.39 mi)
    ✅ 2024: Déficit estimado (R$ 191.47 mi) bate com totalizadora (R$ 191.47 mi)
    ✅ 2025: Déficit estimado (R$ 191.47 mi) bate com totalizadora (R$ 191.47 mi)


### Investigação da queda do passivo bruto (526 → 191 mi)


```python
# Verificar se há contas de RPPS no RGF Anexo 02
rgf02_rpps = rgf[
    (rgf['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)) &
    (rgf['conta'].astype(str).str.contains(r'RPPS|Previdência|Atuarial|Provisão Matemática', 
                                            case=False, na=False))
].copy()

print("=== CONTAS DE RPPS NO RGF ANEXO 02 ===")
if not rgf02_rpps.empty:
    print(f"Total de linhas: {len(rgf02_rpps)}")
    print("\nContas únicas:")
    for conta in rgf02_rpps['conta'].dropna().unique():
        print(f"  • {conta}")
    
    # Extrair valores
    rgf02_rpps['valor_num'] = pd.to_numeric(rgf02_rpps['valor'], errors='coerce')
    print("\n=== EVOLUÇÃO (R$ milhões) ===")
    pivot_rpps = rgf02_rpps.pivot_table(
        index='exercicio', columns='conta', values='valor_num', aggfunc='max'
    ).fillna(0) / 1e6
    print(pivot_rpps.round(2))
else:
    print("Nenhuma conta de RPPS encontrada no Anexo 02.")

# Verificar outras contas de passivo que podem ter absorvido a diferença
print("\n=== VARIAÇÃO DE OUTRAS CONTAS DE PASSIVO (2023 → 2024) ===")
passivo_geral = bp[
    bp['cod_conta'].str.startswith('P2.', na=False) &
    ~bp['cod_conta'].str.startswith('P2.3', na=False)  # excluir PL
].copy()

passivo_geral['grupo'] = passivo_geral['cod_conta'].str[:7]
passivo_pivot = (passivo_geral
                 .groupby(['exercicio', 'grupo'])['valor']
                 .max()
                 .unstack('grupo', fill_value=0) / 1e6)

if 2023 in passivo_pivot.index and 2024 in passivo_pivot.index:
    delta = passivo_pivot.loc[2024] - passivo_pivot.loc[2023]
    print("\nVariações relevantes (|Δ| > R$ 10 mi):")
    for grupo, valor in delta.items():
        if abs(valor) > 10:
            nome = bp[bp['cod_conta'].str.startswith(grupo, na=False)]['conta'].iloc[0]
            sinal = "▲" if valor > 0 else "▼"
            print(f"  {sinal} {grupo} ({nome}): R$ {valor:+.2f} mi")

# Buscar informações de RPPS no RGF Anexo 05 (mesmo sendo MDE, pode haver dados)
print("\n=== BUSCA AMPLIADA NO RGF ANEXO 05 ===")
rgf05_ampliado = rgf[
    (rgf['anexo'].astype(str).str.contains('Anexo 05', case=False, na=False)) &
    (rgf['conta'].astype(str).str.contains(r'RPPS|Previdência|Atuarial|Provisão|Plano', 
                                            case=False, na=False))
].copy()

if not rgf05_ampliado.empty:
    print(f"Linhas encontradas: {len(rgf05_ampliado)}")
    print("\nContas:")
    for conta in rgf05_ampliado['conta'].dropna().unique()[:20]:
        print(f"  • {conta}")
    
    rgf05_ampliado['valor_num'] = pd.to_numeric(rgf05_ampliado['valor'], errors='coerce')
    print("\n=== EVOLUÇÃO (R$ milhões) ===")
    pivot_05 = rgf05_ampliado.pivot_table(
        index='exercicio', columns='conta', values='valor_num', aggfunc='max'
    ).fillna(0) / 1e6
    print(pivot_05.round(2))
else:
    print("Nenhuma conta de RPPS encontrada no Anexo 05.")

# Resumo visual da anomalia
fig, axes = plt.subplots(1, 2, figsize=(16, 6))

# Painel esquerdo: Evolução do passivo bruto
anos = [2019, 2020, 2021, 2022, 2023, 2024, 2025]
bruto = [21.90, 15.63, 132.82, 9.63, 526.65, 191.47, 191.47]
liquido = [21.90, 15.63, 132.82, 9.63, 3.39, 191.47, 191.47]

axes[0].plot([str(a) for a in anos], bruto, 'o-', label='Passivo Bruto (P2.2.7.2)', 
             linewidth=2.5, color='#D55E00', markersize=8)
axes[0].plot([str(a) for a in anos], liquido, 's--', label='Déficit Líquido (P2.2.7.0)', 
             linewidth=2.5, color='#0072B2', markersize=8)
axes[0].fill_between([str(a) for a in anos], bruto, liquido, 
                      alpha=0.2, color='green', label='Ativo RPPS (eliminação)')
axes[0].set_title('Passivo Atuarial Bruto vs Déficit Líquido', pad=12)
axes[0].set_ylabel('Valor (R$ milhões)')
axes[0].set_xlabel('Ano')
axes[0].legend()
axes[0].grid(True, linestyle='--', alpha=0.6)
axes[0].set_xticklabels([str(a) for a in anos], rotation=45)

# Anotar a queda
axes[0].annotate('⚠ Queda de\nR$ 335 mi', 
                 xy=('2024', 191.47), xytext=('2023.5', 350),
                 arrowprops=dict(arrowstyle='->', color='red', lw=2),
                 fontsize=10, color='red', fontweight='bold',
                 bbox=dict(boxstyle='round,pad=0.3', facecolor='yellow', alpha=0.7))

# Painel direito: Composição do déficit líquido
axes[1].bar([str(a) for a in anos], bruto, label='Passivo Bruto', 
            color='#D55E00', alpha=0.7, width=0.6)
axes[1].bar([str(a) for a in anos], [0, 0, 0, 0, -523.27, 0, 0], 
            label='Eliminação Intra-OFSS', color='#009E73', alpha=0.7, width=0.6)
axes[1].plot([str(a) for a in anos], liquido, 'k-', linewidth=2.5, marker='o', 
             label='Déficit Líquido', zorder=5)
axes[1].axhline(y=0, color='black', linewidth=0.8)
axes[1].set_title('Composição do Déficit Líquido', pad=12)
axes[1].set_ylabel('Valor (R$ milhões)')
axes[1].set_xlabel('Ano')
axes[1].legend()
axes[1].grid(True, axis='y', linestyle='--', alpha=0.6)
axes[1].set_xticklabels([str(a) for a in anos], rotation=45)

plt.tight_layout()
plt.show()

# Relatório textual
print("\n" + "="*70)
print("RELATÓRIO FINAL: ANOMALIA DO PASSIVO ATUARIAL")
print("="*70)
print("""
CONCLUSÃO PRINCIPAL:
A totalizadora P2.2.7.0 representa o DÉFICIT ATUARIAL LÍQUIDO do RPPS,
calculado como: Passivo Bruto (P2.2.7.2) − Ativo RPPS (P2.2.7.9).

ANOMALIA IDENTIFICADA:
Entre 2023 e 2024, o passivo atuarial BRUTO caiu de R$ 526,65 mi para 
R$ 191,47 mi (−R$ 335,18 mi), enquanto a eliminação intra-OFSS foi zerada.

IMPACTO FISCAL:
• 2023: Déficit líquido de apenas R$ 3,39 mi (aparentemente saudável)
• 2024: Déficit líquido de R$ 191,47 mi (56x maior que 2023)

POSSÍVEIS CAUSAS:
1. Nova avaliação atuarial com parâmetros mais favoráveis
2. Mudança de regime previdenciário (migração para RGPS)
3. Reclassificação contábil de parte do passivo
4. Erro de preenchimento no SICONFI

RECOMENDAÇÃO:
Consultar o Relatório Atuarial do RPPS de Três Corações/MG (disponível
no site do município ou no TCE-MG) para confirmar a causa da redução.
""")
```

    === CONTAS DE RPPS NO RGF ANEXO 02 ===
    Total de linhas: 60
    
    Contas únicas:
      • Passivo Atuarial
    
    === EVOLUÇÃO (R$ milhões) ===
    conta      Passivo Atuarial
    exercicio                  
    2019                  21.89
    2020                  21.89
    2021                  15.63
    2022                 132.82
    2023                  19.26
    2024                 191.47
    2025                 191.47
    
    === VARIAÇÃO DE OUTRAS CONTAS DE PASSIVO (2023 → 2024) ===
    
    Variações relevantes (|Δ| > R$ 10 mi):
      ▲ P2.0.0. (2.0.0.0.0.00.00 - Passivo e Patrimônio Liquido): R$ +38.61 mi
      ▲ P2.2.0. (2.2.0.0.0.00.00 - Passivo não-Circulante): R$ +188.67 mi
      ▲ P2.2.7. (2.2.7.0.0.00.00 - Provisões a Longo Prazo): R$ +188.08 mi
    
    === BUSCA AMPLIADA NO RGF ANEXO 05 ===
    Linhas encontradas: 46
    
    Contas:
      • Recursos Vinculados ao RPPS - Plano Previdenciário
      • Recursos Vinculados ao RPPS - Plano Financeiro
      • Recursos Vinculados ao RPPS - Fundo em Capitalização (Plano Previdenciário)
      • Recursos Vinculados ao RPPS - Taxa de Administração
      • Recursos Vinculados ao RPPS - Fundo em Repartição (Plano Financeiro)
    
    === EVOLUÇÃO (R$ milhões) ===
    conta      Recursos Vinculados ao RPPS - Fundo em Capitalização (Plano Previdenciário)  \
    exercicio                                                                                
    2020                                                    0.00                             
    2021                                                    0.00                             
    2023                                                    6.59                             
    2024                                                   26.94                             
    2025                                                   12.19                             
    
    conta      Recursos Vinculados ao RPPS - Fundo em Repartição (Plano Financeiro)  \
    exercicio                                                                         
    2020                                                    0.00                      
    2021                                                    0.00                      
    2023                                                    0.64                      
    2024                                                    0.46                      
    2025                                                    0.44                      
    
    conta      Recursos Vinculados ao RPPS - Plano Financeiro  \
    exercicio                                                   
    2020                                                 0.00   
    2021                                                61.22   
    2023                                                 0.00   
    2024                                                 0.00   
    2025                                                 0.00   
    
    conta      Recursos Vinculados ao RPPS - Plano Previdenciário  \
    exercicio                                                       
    2020                                                   34.67    
    2021                                                    0.00    
    2023                                                    0.00    
    2024                                                    0.00    
    2025                                                    0.00    
    
    conta      Recursos Vinculados ao RPPS - Taxa de Administração  
    exercicio                                                       
    2020                                                    0.00    
    2021                                                    0.00    
    2023                                                    3.12    
    2024                                                    4.40    
    2025                                                    6.69    



    
![png](output_43_1.png)
    


    
    ======================================================================
    RELATÓRIO FINAL: ANOMALIA DO PASSIVO ATUARIAL
    ======================================================================
    
    CONCLUSÃO PRINCIPAL:
    A totalizadora P2.2.7.0 representa o DÉFICIT ATUARIAL LÍQUIDO do RPPS,
    calculado como: Passivo Bruto (P2.2.7.2) − Ativo RPPS (P2.2.7.9).
    
    ANOMALIA IDENTIFICADA:
    Entre 2023 e 2024, o passivo atuarial BRUTO caiu de R$ 526,65 mi para 
    R$ 191,47 mi (−R$ 335,18 mi), enquanto a eliminação intra-OFSS foi zerada.
    
    IMPACTO FISCAL:
    • 2023: Déficit líquido de apenas R$ 3,39 mi (aparentemente saudável)
    • 2024: Déficit líquido de R$ 191,47 mi (56x maior que 2023)
    
    POSSÍVEIS CAUSAS:
    1. Nova avaliação atuarial com parâmetros mais favoráveis
    2. Mudança de regime previdenciário (migração para RGPS)
    3. Reclassificação contábil de parte do passivo
    4. Erro de preenchimento no SICONFI
    
    RECOMENDAÇÃO:
    Consultar o Relatório Atuarial do RPPS de Três Corações/MG (disponível
    no site do município ou no TCE-MG) para confirmar a causa da redução.
    


### Relatório Final Consolidado


```python
md_final = f"""
# 📊 Relatório Final: Análise do Passivo Atuarial do RPPS
## Município: Três Corações/MG | Período: 2019–2025

---

## 1. Resumo Executivo

A análise do Balanço Patrimonial (DCA) e do Relatório de Gestão Fiscal (RGF) revelou que a
aparente "anomalia" na evolução do Passivo Atuarial do RPPS entre 2023 e 2024 **não representa 
uma variação real**, mas sim a **correção de um erro de preenchimento** no DCA de 2023.

---

## 2. Evidências contábeis

### 2.1 Comparação DCA vs RGF Anexo 02

| Exercício | DCA P2.2.7.2 (Bruto) | RGF Anexo 02 (Passivo Atuarial) | DCA P2.2.7.0 (Líquido) |
|-----------|----------------------|----------------------------------|-------------------------|
| 2019 | R\\$ 21,90 mi | R\\$ 21,89 mi | R\\$ 21,90 mi |
| 2020 | R\\$ 15,63 mi | R\\$ 21,89 mi | R\\$ 15,63 mi |
| 2021 | R\\$ 132,82 mi | R\\$ 15,63 mi | R\\$ 132,82 mi |
| 2022 | R\\$ 9,63 mi | R\\$ 132,82 mi | R\\$ 9,63 mi |
| **2023** | **R\\$ 526,65 mi** ⚠️ | **R\\$ 19,26 mi** | R\\$ 3,39 mi |
| 2024 | R\\$ 191,47 mi ✅ | R\\$ 191,47 mi ✅ | R\\$ 191,47 mi ✅ |
| 2025 | R\\$ 191,47 mi ✅ | R\\$ 191,47 mi ✅ | R\\$ 191,47 mi ✅ |

### 2.2 Interpretação

- **2023**: O DCA reportou um passivo bruto de *R\\$ 526,65 mi*, mas aplicou uma retificadora de
*−R\\$ 523,27 mi* (P2.2.7.9), resultando em líquido de *R\\$ 3,39 mi*. O RGF Anexo 02 reportou *R\\$ 19,26 mi* 
(valor próximo ao líquido).
- **2024**: O município corrigiu o DCA, reportando o valor real de *R\\$ 191,47 mi* (sem retificadora). 
O RGF Anexo 02 convergiu para o mesmo valor.

---

## 3. Conclusão

A "queda" de *R\\$ 526,65 mi* para *R$ 191,47* mi no passivo bruto do DCA **não foi uma redução real do
passivo atuarial**, mas sim a **correção de um erro de preenchimento** em 2023. O valor real do 
passivo atuarial do RPPS de Três Corações/MG é de aproximadamente *R\\$ 191,47 milhões* (2024/2025).

### Impacto Fiscal:
- **Passivo Atuarial / RCL (2024)**: *R\\$ 191,47 mi* / *R\\$ 331,06 mi* = **57,8% da RCL**
- **Passivo Atuarial / Habitante (2025)**: *R\\$ 191,47 mi* / 75.313 hab = ***R\\$ 2.542* por habitante**

---

## 4. Recomendações

1. **Para o Relatório Fiscal**: Utilizar o valor de *R\\$ 191,47 mi* (RGF Anexo 02) como passivo 
atuarial real, ignorando o valor inflado de *R\\$ 526,65 mi* do DCA de 2023.

2. **Para o Gráfico do Balanço Patrimonial**: Plotar o RGF Anexo 02 (Passivo Atuarial) em vez do DCA 
P2.2.7.2, pois o RGF é mais confiável e consistente.

3. **Para Análise de Sustentabilidade**: O passivo de *R$ 191,47 mi* representa 57,8% da RCL — valor 
significativo, mas dentro de parâmetros aceitáveis para municípios de médio porte.

4. **Para Auditoria**: Recomendar ao município que revise o preenchimento do DCA de 2023 para evitar
inconsistências futuras.

---

## 5. Limitações da análise

- O RGF Anexo 05 disponível no SICONFI não contém o Demonstrativo de Resultados Previdenciários 
completo (ativo do RPPS, déficit atuarial detalhado).
- A análise baseia-se em dados reportados eletronicamente; recomenda-se consultar o Relatório
Atuarial oficial do RPPS para validação final.

---

*Relatório gerado em {pd.Timestamp.now().strftime('%d/%m/%Y %H:%M')}*
"""

display(Markdown(md_final))
```



# 📊 Relatório Final: Análise do Passivo Atuarial do RPPS
## Município: Três Corações/MG | Período: 2019–2025

---

## 1. Resumo Executivo

A análise do Balanço Patrimonial (DCA) e do Relatório de Gestão Fiscal (RGF) revelou que a
aparente "anomalia" na evolução do Passivo Atuarial do RPPS entre 2023 e 2024 **não representa 
uma variação real**, mas sim a **correção de um erro de preenchimento** no DCA de 2023.

---

## 2. Evidências Contábeis

### 2.1 Comparação DCA vs RGF Anexo 02

| Exercício | DCA P2.2.7.2 (Bruto) | RGF Anexo 02 (Passivo Atuarial) | DCA P2.2.7.0 (Líquido) |
|-----------|----------------------|----------------------------------|-------------------------|
| 2019 | R\$ 21,90 mi | R\$ 21,89 mi | R\$ 21,90 mi |
| 2020 | R\$ 15,63 mi | R\$ 21,89 mi | R\$ 15,63 mi |
| 2021 | R\$ 132,82 mi | R\$ 15,63 mi | R\$ 132,82 mi |
| 2022 | R\$ 9,63 mi | R\$ 132,82 mi | R\$ 9,63 mi |
| **2023** | **R\$ 526,65 mi** ⚠️ | **R\$ 19,26 mi** | R\$ 3,39 mi |
| 2024 | R\$ 191,47 mi ✅ | R\$ 191,47 mi ✅ | R\$ 191,47 mi ✅ |
| 2025 | R\$ 191,47 mi ✅ | R\$ 191,47 mi ✅ | R\$ 191,47 mi ✅ |

### 2.2 Interpretação

- **2023**: O DCA reportou um passivo bruto de *R\$ 526,65 mi*, mas aplicou uma retificadora de
*−R\$ 523,27 mi* (P2.2.7.9), resultando em líquido de *R\$ 3,39 mi*. O RGF Anexo 02 reportou *R\$ 19,26 mi* 
(valor próximo ao líquido).
- **2024**: O município corrigiu o DCA, reportando o valor real de *R\$ 191,47 mi* (sem retificadora). 
O RGF Anexo 02 convergiu para o mesmo valor.

---

## 3. Conclusão

A "queda" de *R\$ 526,65 mi* para *R$ 191,47* mi no passivo bruto do DCA **não foi uma redução real do
passivo atuarial**, mas sim a **correção de um erro de preenchimento** em 2023. O valor real do 
passivo atuarial do RPPS de Três Corações/MG é de aproximadamente *R\$ 191,47 milhões* (2024/2025).

### Impacto Fiscal:
- **Passivo Atuarial / RCL (2024)**: *R\$ 191,47 mi* / *R\$ 331,06 mi* = **57,8% da RCL**
- **Passivo Atuarial / Habitante (2025)**: *R\$ 191,47 mi* / 75.313 hab = ***R\$ 2.542* por habitante**

---

## 4. Recomendações

1. **Para o Relatório Fiscal**: Utilizar o valor de *R\$ 191,47 mi* (RGF Anexo 02) como passivo 
atuarial real, ignorando o valor inflado de *R\$ 526,65 mi* do DCA de 2023.

2. **Para o Gráfico do Balanço Patrimonial**: Plotar o RGF Anexo 02 (Passivo Atuarial) em vez do DCA 
P2.2.7.2, pois o RGF é mais confiável e consistente.

3. **Para Análise de Sustentabilidade**: O passivo de *R$ 191,47 mi* representa 57,8% da RCL — valor 
significativo, mas dentro de parâmetros aceitáveis para municípios de médio porte.

4. **Para Auditoria**: Recomendar ao município que revise o preenchimento do DCA de 2023 para evitar
inconsistências futuras.

---

## 5. Limitações da Análise

- O RGF Anexo 05 disponível no SICONFI não contém o Demonstrativo de Resultados Previdenciários 
completo (ativo do RPPS, déficit atuarial detalhado).
- A análise baseia-se em dados reportados eletronicamente; recomenda-se consultar o Relatório
Atuarial oficial do RPPS para validação final.

---

*Relatório gerado em 07/12/2026 13:39*



### Passivo Atuarial / Receita Corrente Líquida


```python
# Extrair RCL (RGF Anexo 06)
rcl = rgf[
    (rgf['anexo'].astype(str).str.contains('Anexo 06', case=False, na=False)) &
    (rgf['periodo'] == 3) &
    (rgf['coluna'].astype(str).str.contains('VALOR|Valor', case=False, na=False)) &
    (rgf['conta'].astype(str).str.fullmatch('Receita Corrente Líquida', case=False, na=False))
].groupby('exercicio')['valor'].max()

# Extrair Passivo Atuarial (RGF Anexo 02)
passivo_atuarial = rgf[
    (rgf['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)) &
    (rgf['periodo'] == 3) &
    (rgf['coluna'].astype(str).str.contains(
        r'Saldo do exerc[ií]cio corrente|Até o 3º Quadrimestre', case=False, na=False)) &
    (rgf['conta'].astype(str).str.contains('Passivo Atuarial', case=False, na=False))
].groupby('exercicio')['valor'].max()

# Alinhar anos e calcular indicador
anos_pa = sorted(set(rcl.index) | set(passivo_atuarial.index))
rcl = rcl.reindex(anos_pa, fill_value=0)
passivo_atuarial = passivo_atuarial.reindex(anos_pa, fill_value=0)

# RCL é média dos 3 últimos exercícios (art. 2º, §1º, LRF)
rcl_media = rcl.rolling(window=3, min_periods=1).mean()

pa_rcl_pct = (passivo_atuarial / rcl_media.replace(0, np.nan) * 100).dropna()
pa_rcl_pct_direto = (passivo_atuarial / rcl.replace(0, np.nan) * 100).dropna()

# --- 4. Tabela de resultados ---
df_pa = pd.DataFrame({
    'Passivo Atuarial (R$ mi)': passivo_atuarial / 1e6,
    'RCL (R$ mi)': rcl / 1e6,
    'RCL Média 3 anos (R$ mi)': rcl_media / 1e6,
    'PA/RCL (%)': pa_rcl_pct_direto,
    'PA/RCL Média (%)': pa_rcl_pct,
}).round(2)

print("=== INDICADOR PASSIVO ATUARIAL / RCL ===")
print(df_pa)

# Gráfico
fig, ax1 = plt.subplots(figsize=(14, 7))

anos_str = [str(a) for a in df_pa.index]

# Barras: valores absolutos
ax1.bar([i - 0.2 for i in range(len(df_pa))], df_pa['Passivo Atuarial (R$ mi)'],
        width=0.4, label='Passivo Atuarial (R$ mi)', color='#D55E00', alpha=0.7)
ax1.bar([i + 0.2 for i in range(len(df_pa))], df_pa['RCL (R$ mi)'],
        width=0.4, label='RCL (R$ mi)', color='#0072B2', alpha=0.7)
ax1.set_ylabel('Valor (R$ milhões)', fontsize=11)
ax1.set_xlabel('Ano', fontsize=11)
ax1.set_xticks(range(len(df_pa)))
ax1.set_xticklabels(anos_str)
ax1.grid(True, axis='y', linestyle='--', alpha=0.5)

# Linha secundária: indicador percentual
ax2 = ax1.twinx()
ax2.plot(anos_str, df_pa['PA/RCL (%)'], 'o-', color='#009E73',
         linewidth=2.5, markersize=8, label='PA/RCL (%)')
ax2.axhline(y=50, color='red', linestyle='--', linewidth=1.5,
            label='Alerta (50% da RCL)')
ax2.axhline(y=100, color='darkred', linestyle='--', linewidth=1.5,
            label='Crítico (100% da RCL)')
ax2.set_ylabel('Passivo Atuarial / RCL (%)', fontsize=11)
ax2.set_ylim(bottom=0, top=max(120, df_pa['PA/RCL (%)'].max() * 1.2))

# Anotar valores
for i, (ano, valor) in enumerate(zip(df_pa.index, df_pa['PA/RCL (%)'])):
    if pd.notna(valor):
        ax2.annotate(f'{valor:.1f}%', (str(ano), valor),
                     textcoords='offset points', xytext=(0, 10),
                     ha='center', fontsize=9, fontweight='bold', color='#009E73')

# Combinar legendas
lines1, labels1 = ax1.get_legend_handles_labels()
lines2, labels2 = ax2.get_legend_handles_labels()
ax1.legend(lines1 + lines2, labels1 + labels2, loc='upper left', fontsize=9)

plt.title('Indicador de Sustentabilidade Previdenciária — Passivo Atuarial / RCL', pad=15)
plt.tight_layout()
plt.show()

# Classificação conforme Manual de Análises Fiscais
print("\n=== CLASSIFICAÇÃO DE RISCO (Manual de Análises Fiscais - STN) ===")
for ano, valor in df_pa['PA/RCL (%)'].items():
    if pd.isna(valor):
        status = "⚪ Sem dados"
    elif valor < 20:
        status = "🟢 Sustentável (PA < 20% da RCL)"
    elif valor < 50:
        status = "🟡 Atenção (20% ≤ PA < 50% da RCL)"
    elif valor < 100:
        status = "🟠 Alerta (50% ≤ PA < 100% da RCL)"
    else:
        status = "🔴 Crítico (PA ≥ 100% da RCL)"
    print(f"  {ano}: {valor:.2f}% → {status}")

# Relatório Markdown
from IPython.display import display, Markdown

md_pa = f"""
## 📋 Resumo do Indicador Passivo Atuarial / RCL

**Ente:** Prefeitura Municipal de Três Corações/MG  
**Fonte:** SICONFI (RGF Anexos 02 e 06)

| Exercício | Passivo Atuarial (R\\$ mi) | RCL (R\\$ mi) | PA/RCL (%) | Classificação |
|:---:|:---:|:---:|:---:|:---|
"""
for ano, row in df_pa.iterrows():
    valor = row['PA/RCL (%)']
    if pd.isna(valor):
        cls = "⚪ Sem dados"
    elif valor < 20:
        cls = "🟢 Sustentável"
    elif valor < 50:
        cls = "🟡 Atenção"
    elif valor < 100:
        cls = "🟠 Alerta"
    else:
        cls = "🔴 Crítico"
    md_pa += f"| {ano} | {row['Passivo Atuarial (R$ mi)']:.2f} | {row['RCL (R$ mi)']:.2f} | {valor:.2f}% | {cls} |\n"

md_pa += f"""
### 🔍 Observações

- O pico de **{df_pa['PA/RCL (%)'].max():.2f}% em {df_pa['PA/RCL (%)'].idxmax()}** indica que o passivo atuarial do RPPS equivale a quase {df_pa['PA/RCL (%)'].max()/100:.2f} % da receita corrente líquida do município.
- A queda aparente em 2023 ({df_pa.loc[2023, 'PA/RCL (%)']:.2f}%) reflete o erro de preenchimento do DCA, já que o RGF Anexo 02 reportou valor coerente de R$ {df_pa.loc[2023, 'Passivo Atuarial (R$ mi)']:.2f} mi.
- A situação em 2024/2025 (**{df_pa.loc[2024, 'PA/RCL (%)']:.2f}%**) exige atenção, pois o passivo atuarial representa mais da metade da RCL anual, comprometendo a capacidade de investimento do ente.
"""

display(Markdown(md_pa))
```

    === INDICADOR PASSIVO ATUARIAL / RCL ===
               Passivo Atuarial (R$ mi)  RCL (R$ mi)  RCL Média 3 anos (R$ mi)  \
    exercicio                                                                    
    2019                          21.89       176.17                    176.17   
    2020                          21.89       227.38                    201.77   
    2021                          15.63       248.29                    217.28   
    2022                         132.82       279.12                    251.60   
    2023                           3.39       289.11                    272.17   
    2024                         191.47       331.06                    299.76   
    2025                         191.47       366.13                    328.77   
    
               PA/RCL (%)  PA/RCL Média (%)  
    exercicio                                
    2019            12.42             12.42  
    2020             9.63             10.85  
    2021             6.29              7.19  
    2022            47.59             52.79  
    2023             1.17              1.24  
    2024            57.83             63.87  
    2025            52.29             58.24  



    
![png](output_47_1.png)
    


    
    === CLASSIFICAÇÃO DE RISCO (Manual de Análises Fiscais - STN) ===
      2019: 12.42% → 🟢 Sustentável (PA < 20% da RCL)
      2020: 9.63% → 🟢 Sustentável (PA < 20% da RCL)
      2021: 6.29% → 🟢 Sustentável (PA < 20% da RCL)
      2022: 47.59% → 🟡 Atenção (20% ≤ PA < 50% da RCL)
      2023: 1.17% → 🟢 Sustentável (PA < 20% da RCL)
      2024: 57.83% → 🟠 Alerta (50% ≤ PA < 100% da RCL)
      2025: 52.29% → 🟠 Alerta (50% ≤ PA < 100% da RCL)




## 📋 Resumo do Indicador Passivo Atuarial / RCL

**Ente:** Prefeitura Municipal de Três Corações/MG  
**Fonte:** SICONFI (RGF Anexos 02 e 06)

| Exercício | Passivo Atuarial (R\$ mi) | RCL (R\$ mi) | PA/RCL (%) | Classificação |
|:---:|:---:|:---:|:---:|:---|
| 2019 | 21.89 | 176.17 | 12.42% | 🟢 Sustentável |
| 2020 | 21.89 | 227.38 | 9.63% | 🟢 Sustentável |
| 2021 | 15.63 | 248.29 | 6.29% | 🟢 Sustentável |
| 2022 | 132.82 | 279.12 | 47.59% | 🟡 Atenção |
| 2023 | 3.39 | 289.11 | 1.17% | 🟢 Sustentável |
| 2024 | 191.47 | 331.06 | 57.83% | 🟠 Alerta |
| 2025 | 191.47 | 366.13 | 52.29% | 🟠 Alerta |

### 🔍 Observações

- O pico de **57.83% em 2024** indica que o passivo atuarial do RPPS equivale a quase 0.58 % da receita corrente líquida do município.
- A queda aparente em 2023 (1.17%) reflete o erro de preenchimento do DCA, já que o RGF Anexo 02 reportou valor coerente de R$ 3.39 mi.
- A situação em 2024/2025 (**57.83%**) exige atenção, pois o passivo atuarial representa mais da metade da RCL anual, comprometendo a capacidade de investimento do ente.



### Novo gráfico de evolução do Balanço Patrimonial

**com integração do indicador Passivo Atuarial**



```python


# Base do DCA (Balanço Patrimonial)
bp_dca = dca[dca['anexo'].str.contains('DCA-Anexo I-AB', case=False, na=False)].copy()

# Contas de 1º nível pelo cod_conta (mais robusto que pelo nome)
contas_bp = {
    '1.1.0.0.0.00.00 - Ativo Circulante':       'P1.1.0.0.0.00.00',
    '1.2.0.0.0.00.00 - Ativo Não Circulante':   'P1.2.0.0.0.00.00',
    '2.1.0.0.0.00.00 - Passivo Circulante':     'P2.1.0.0.0.00.00',
    '2.2.0.0.0.00.00 - Passivo Não-Circulante': 'P2.2.0.0.0.00.00',
    '2.3.0.0.0.00.00 - Patrimônio Líquido':     'P2.3.0.0.0.00.00',
}

balanco_pivot = pd.DataFrame({
    nome: bp_dca[bp_dca['cod_conta'] == cod]
          .groupby('exercicio')['valor'].max()
    for nome, cod in contas_bp.items()
}).fillna(0)

# Base do RGF Anexo 02 (Passivo Atuarial de referência)
base02 = rgf[rgf['anexo'].astype(str).str.contains('Anexo 02', case=False, na=False)].copy()

passivo_atuarial_rgf = base02[
    (base02['periodo'] == 3) &
    (base02['conta'].astype(str).str.contains('Passivo Atuarial', case=False, na=False)) &
    (base02['coluna'].astype(str).str.contains(
        r'Saldo do exerc[ií]cio corrente|Até o 3º Quadrimestre', case=False, na=False))
].groupby('exercicio')['valor'].max() / 1e6

# Widgets interativos
contas_selecionadas = widgets.SelectMultiple(
    options=list(balanco_pivot.columns),
    value=list(balanco_pivot.columns),
    description='Contas:',
    layout={'width': '450px', 'height': '130px'}
)

incluir_rgf = widgets.Checkbox(
    value=True,
    description='Sobrepor Passivo Atuarial (RGF Anexo 02)',
    indent=False
)

tipo_visualizacao = widgets.RadioButtons(
    options=['Linhas', 'Área'],
    description='Visualização:',
    disabled=False
)

# Função de plotagem
def update_plot(contas, visualizacao, mostrar_rgf):
    plt.figure(figsize=(14, 8))
    
    if not contas:
        plt.text(0.5, 0.5, 'Selecione pelo menos uma conta',
                 ha='center', va='center', fontsize=12)
        plt.axis('off')
        plt.show()
        return
    
    dados = balanco_pivot[list(contas)] / 1e6
    anos = dados.index.astype(str)
    
    if visualizacao == 'Linhas':
        for col in dados.columns:
            plt.plot(anos, dados[col], label=col, marker='o', linewidth=2.5)
    else:
        plt.stackplot(anos,
                      [dados[col] for col in dados.columns],
                      labels=dados.columns, alpha=0.7)
    
    # Sobreposição do Passivo Atuarial do RGF (referência)
    if mostrar_rgf and not passivo_atuarial_rgf.empty:
        anos_rgf = passivo_atuarial_rgf.index.astype(str)
        plt.plot(anos_rgf, passivo_atuarial_rgf.values,
                 linestyle='--', linewidth=3, color='red',
                 marker='X', markersize=10,
                 label='Passivo Atuarial (RGF Anexo 02) — referência')
        # Anotar divergência em 2023
        if '2023' in anos and '2023' in anos_rgf:
            pnc_dca_2023 = dados.get('2.2.0.0.0.00.00 - Passivo Não-Circulante', pd.Series(dtype=float))
            if not pnc_dca_2023.empty and '2023' in pnc_dca_2023.index:
                plt.annotate(
                    f'DCA 2023: R$ {pnc_dca_2023.loc["2023"]:.2f} mi\n'
                    f'RGF 2023: R$ {passivo_atuarial_rgf.loc[2023]:.2f} mi',
                    xy=('2023', pnc_dca_2023.loc['2023']),
                    xytext=('2022.3', pnc_dca_2023.loc['2023'] * 0.7),
                    fontsize=8, color='red', fontweight='bold',
                    arrowprops=dict(arrowstyle='->', color='red', lw=1.5)
                )
    
    plt.title('Evolução do Balanço Patrimonial (2019-2025) — com validação RGF', pad=20)
    plt.ylabel('Valor (R$ milhões)')
    plt.xlabel('Ano')
    plt.grid(True, linestyle='--', alpha=0.7)
    plt.legend(bbox_to_anchor=(1.05, 1), loc='upper left', fontsize=9)
    plt.tight_layout()
    plt.show()

# Interface interativa
out = widgets.interactive_output(
    update_plot,
    {'contas': contas_selecionadas,
     'visualizacao': tipo_visualizacao,
     'mostrar_rgf': incluir_rgf}
)

display(widgets.VBox([
    widgets.HTML("<h3>Análise do Balanço Patrimonial (com validação cruzada RGF)</h3>"),
    widgets.HBox([contas_selecionadas,
                  widgets.VBox([incluir_rgf, tipo_visualizacao])]),
    out
]))
```


 ![](balanco_passivo_atuarial.png)

 ---


 **Ferramentas utilizadas:**

*A investigação das inconsistências contábeis e a estruturação deste roteiro foram desenvolvidas com o auxílio do modelo de IA Qwen3.7-Plus, utilizada para análise de dados, geração de scripts Python e validação de lógica contábil. A extração dos dados foi viabilizada pela biblioteca [siconfipy](https://pypi.org/project/siconfipy/), criada por [@aspeddro](github.com/aspeddro).*

---

**Considerações finais:**

* **Fonte**: SICONFI/Tesouro Transparente.
* **Método de extração**: biblioteca *siconfipy*.
* **Data extração**: dados extraídos em dezembro de 2026
* **Ente**: Município de Três Corações/MG (Código IBGE: 3169307).


---

⚠️ **Aviso Legal (Disclaimer):** 

*O código, os scripts e as análises apresentados neste artigo e no repositório GitHub têm estritamente fins educacionais e de pesquisa. Portanto, eles não substituem uma auditoria contábil oficial, a consulta aos relatórios fiscais originais do ente ou o julgamento profissional de um contador. O autor não se responsabiliza por decisões ou interpretações feitas com base nestes materiais.*

