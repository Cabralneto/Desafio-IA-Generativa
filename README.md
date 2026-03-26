#TOTVS - Fundamentos de Engenharia de Dados e Machine Learning

Projeto desenvolvido durante a **TOTVS - Fundamentos de Engenharia de Dados e Machine Learning**, explorando o fluxo **ETL (Extração, Transformação e Carregamento)** com Python e IA Generativa.

## Sobre o Projeto

O objetivo é gerar mensagens de marketing personalizadas para clientes bancários usando IA, passando pelos três estágios do ETL:

| Etapa | Descrição | Tecnologia |
|-------|-----------|------------|
| **Extract** | Carrega dados dos usuarios | Lista Python ou CSV + Pandas |
| **Transform** | Gera mensagens personalizadas com IA | Anthropic Claude API |
| **Load** | Salva os resultados localmente | JSON + CSV |

> A API original da Santander Dev Week foi descontinuada. Esta versão usa dados locais na extração e salva os resultados em arquivo na etapa de Load.

## Tecnologias

- Python 3.9+
- [Anthropic SDK](https://github.com/anthropic-ai/anthropic-sdk-python)
- Pandas

## Como Rodar

### 1. Clone o repositório

```bash
git clone https://github.com/seu-usuario/santander-dev-week-2023.git
cd santander-dev-week-2023
```

### 2. Instale as dependências

```bash
pip install -r requirements.txt
```

### 3. Configure sua API Key

Acesse [console.anthropic.com](https://console.anthropic.com/api-keys), gere uma chave e substitua no notebook:

```python
anthropic_api_key = 'sua-chave-aqui'
```

### 4. Execute o notebook

Abra o `SantanderDevWeek2023_Atualizado.ipynb` no Jupyter ou no Google Colab e execute as células em ordem.

## Estrutura do Projeto

```
santander-dev-week-2023/
├── SantanderDevWeek2023_Atualizado.ipynb  # Notebook principal
├── SDW2023.csv                            # Dados de exemplo
├── requirements.txt                       # Dependencias
└── README.md                              # Este arquivo
```

## Exemplo de Saída

Após rodar o notebook, dois arquivos são gerados:

- `sdw2023_output_<timestamp>.json` - estrutura completa com todos os dados
- `sdw2023_output_<timestamp>.csv` - resumo com nome e mensagem gerada

```
id | name      | balance | generated_message
1  | Pyterson  | 1500.0  | Pyterson, invista hoje para garantir seu futuro!
2  | Pip       | 350.0   | Pip, cada real investido e um passo rumo a liberdade!
3  | Pep       | 4200.0  | Pep, faca seu dinheiro trabalhar por voce. Invista!
```

## Autor

Feito com base no projeto original da [DIO](https://www.dio.me) durante a Santander Dev Week 2023.
