# Análise de Cancelamento de Clientes

Análise de dados em Python (pandas e Plotly) para entender **por que os clientes cancelam uma assinatura** e quais ações podem reduzir esses cancelamentos.

Projeto desenvolvido como exercício da **Jornada Python (aula 2 - Python Insights)**, da Hashtag Treinamentos.

## Contexto

Uma empresa com mais de 800 mil clientes percebeu que a maioria deles está inativa, ou seja, já cancelou o serviço. O objetivo é identificar os principais motivos dos cancelamentos e propor ações eficientes para reduzi-los.

A base usada no exercício é uma amostra de **50.000 clientes** de um serviço por assinatura.

## Etapas da análise

1. **Importar a base de dados** com o pandas.
2. **Visualizar a base** e remover a coluna `CustomerID`, que é só um identificador e não ajuda na análise.
3. **Corrigir problemas da base:** remover as linhas com valores vazios.
4. **Analisar os cancelamentos:** quantos clientes cancelaram e qual a porcentagem.
5. **Analisar a causa dos cancelamentos:** um histograma de cada coluna, separando os clientes que cancelaram dos que não cancelaram, para ver como cada coluna impacta no cancelamento.

## Principais resultados

Depois de remover as linhas com valores vazios, a base fica com 49.996 clientes, dos quais **28.393 (cerca de 57%) cancelaram**.

Os gráficos mostram três grupos de risco:

- **Contrato mensal:** 100% dos clientes cancelaram.
- **Mais de 4 ligações ao call center:** com 4 ligações cancelam 59%, com 5 ligações 94,5% e com 6 ou mais, 100%.
- **Atraso de pagamento acima de 20 dias:** 100% dos clientes cancelaram.

Retirando esses três grupos da base, a taxa de cancelamento dos clientes restantes cai para cerca de **18%**.

### Ações sugeridas

| Problema identificado | Ação sugerida |
| --- | --- |
| Contrato mensal com 100% de cancelamento | Oferecer descontos nos planos trimestral e anual |
| Mais de 4 ligações ao call center | Criar um processo para resolver o problema do cliente em até 3 ligações |
| Atraso de pagamento acima de 20 dias | Criar uma política para resolver atrasos em até 10 dias (equipe financeira) |

## Visualização dos resultados

Os gráficos abaixo mostram como diferentes características dos clientes estão relacionadas ao cancelamento na base analisada.

### Cancelamento por duração do contrato

![Taxa de cancelamento por duração do contrato](imagens/cancelamento_duracao_contrato.png)

Clientes com contrato mensal apresentam a maior taxa de cancelamento, chegando a 100% nesta base.

### Cancelamento por ligações ao call center

![Taxa de cancelamento por ligações ao call center](imagens/cancelamento_ligacoes_callcenter.png)

A taxa de cancelamento aumenta conforme cresce o número de ligações ao call center, atingindo valores muito altos a partir de cinco ligações.

### Cancelamento por dias de atraso

![Taxa de cancelamento por dias de atraso](imagens/cancelamento_dias_atraso.png)

Clientes com mais de 20 dias de atraso apresentam taxa de cancelamento de 100% nesta base.

## Dados

A base `cancelamentos.csv` é material do curso e **não está incluída neste repositório**. Para baixá-la, acesse a [pasta do enunciado no Google Drive](https://drive.google.com/drive/folders/1uDesZePdkhiraJmiyeZ-w5tfc8XsNYFZ?usp=drive_link) e salve o arquivo na mesma pasta do notebook.

O arquivo tem 50.000 linhas e 12 colunas:

| Coluna | Descrição |
| --- | --- |
| `CustomerID` | Identificador do cliente (removido da análise) |
| `idade` | Idade do cliente |
| `sexo` | Sexo do cliente |
| `tempo_como_cliente` | Tempo como cliente, em meses |
| `frequencia_uso` | Frequência de uso do serviço |
| `ligacoes_callcenter` | Quantidade de ligações ao call center |
| `dias_atraso` | Dias de atraso no pagamento |
| `assinatura` | Tipo de assinatura (Basic, Standard ou Premium) |
| `duracao_contrato` | Duração do contrato (Monthly, Quarterly ou Annual) |
| `total_gasto` | Total gasto pelo cliente |
| `meses_ultima_interacao` | Meses desde a última interação |
| `cancelou` | Variável-alvo: 1 = cancelou, 0 = não cancelou |

## Estrutura do repositório

```text
.
├── imagens/
│   ├── cancelamento_dias_atraso.png
│   ├── cancelamento_duracao_contrato.png
│   └── cancelamento_ligacoes_callcenter.png
├── .gitignore                    # arquivos ignorados pelo Git
├── analise_cancelamentos.ipynb   # notebook com a análise
├── cancelamentos.csv             # NÃO incluído: baixe pelo link da seção Dados
├── README.md
└── requirements.txt              # dependências do projeto
```

## Como executar

Pré-requisito: Python 3.10 ou superior.

```bash
git clone https://github.com/emilibandeira/analise-cancelamento-clientes.git
cd analise-cancelamento-clientes

python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate

pip install -r requirements.txt
```

Baixe a base `cancelamentos.csv` pelo link da seção [Dados](#dados) e salve o arquivo na pasta do projeto, ao lado do notebook.

Abra o `analise_cancelamentos.ipynb` no VS Code ou no Jupyter e execute as células em ordem. Os gráficos do Plotly são interativos e aparecem ao executar o notebook.

## Tecnologias

- Python
- pandas
- Plotly
- Jupyter Notebook

## Créditos

- Enunciado e base de dados: [Hashtag Treinamentos](https://www.hashtagtreinamentos.com/), Jornada Python (aula 2). A base está na [pasta do enunciado](https://drive.google.com/drive/folders/1uDesZePdkhiraJmiyeZ-w5tfc8XsNYFZ?usp=drive_link).
- Desenvolvido por [Emili Bandeira](https://github.com/emilibandeira).
