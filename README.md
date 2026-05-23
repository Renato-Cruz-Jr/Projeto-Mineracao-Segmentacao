# Trabalho Final de Mineração de Dados - Tema 3

## Segmentação Estratégica de Mercado e Agrupamento por Semelhança
**Equipe:** Davi, Éber, Elisa, Jonas Miguel, Joyce, Júlia, Pedro, Renato e Yuri  
**Disciplina:** Mineração de Dados  

---

## 📌 Sobre o Projeto

Este projeto consolida a aplicação prática e teórica de Aprendizado Não Supervisionado usando o algoritmo de particionamento **K-Means**. Nele exploramos como a mineração de dados sem a presença de variáveis-alvo ('labels') possibilita a detecção autônoma de padrões de consumo, gerando Personas Estratégicas para atuação corporativa.

Foram aplicadas todas as normativas teóricas:
- Feature Scaling (Padronização StandardScaler / Z-Score)
- Busca automatizada de K ótimo (Curva do Cotovelo e Teste de Silhueta)
- Extração dos agrupamentos (Clusters) e perfilamento (`groupby`)

## 📊 Dataset Escolhido

Foi escolhido o **Mall Customers Dataset**, um dataset focado no setor de varejo, que possui dados comportamentais (Renda Anual, Pontuação de Gasto) sem variável-resposta (y). Isso o torna o ambiente perfeito para descobrir a estrutura geométrica dos hábitos de compra.

## 🚀 Como Executar

### 1. Preparação do Ambiente 
Crie e ative um ambiente virtual. Depois, instale as dependências.
```bash
pip install -r requirements.txt
```

### 2. Rodando a Análise
Para realizar a segmentação, abra com o Jupyter Notebook:
```bash
jupyter notebook segmentacao_mercado.ipynb
```
O notebook é executável de ponta a ponta e carregará a base do dataset remotamente, padronizará os dados, avaliará as distâncias e salvará os rótulos de cluster.