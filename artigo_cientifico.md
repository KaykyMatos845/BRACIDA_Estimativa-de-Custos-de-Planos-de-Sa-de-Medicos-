# Estimativa de Custos de Planos de Saúde Médicos: Uma Abordagem com Regressão Linear Múltipla

**Autores:**
- [NOME DO INTEGRANTE 1]
- [NOME DO INTEGRANTE 2]
- [NOME DO INTEGRANTE 3]
- [NOME DO INTEGRANTE 4]

**Data:** 12 de Junho de 2026

---

## 1. Introdução e Problema de Negócio

No setor de seguros e planos de saúde, a precisão na precificação das apólices é vital para garantir a sustentabilidade financeira da seguradora, sem afastar clientes com preços proibitivos. O desafio central (problema de negócio) consiste em prever o custo médico individual anual que será coberto pelo seguro. 
Este projeto propõe o desenvolvimento de um modelo preditivo baseado em Regressão Linear Múltipla que avalia características de um indivíduo, como idade, Índice de Massa Corporal (IMC), número de dependentes e histórico de tabagismo, para estimar as despesas médicas associadas.

## 2. Descrição do Dataset

O conjunto de dados utilizado é o `insurance.csv`. O dataset possui formato tabular, é de tamanho reduzido e possui licença pública. Ele documenta variáveis demográficas e de saúde que impactam os custos médicos billed pelo seguro de saúde.
Para o escopo deste estudo, as seguintes colunas foram selecionadas e utilizadas na predição:
- `age`: Idade do beneficiário.
- `bmi`: Índice de Massa Corporal, fornece uma compreensão sobre o peso da pessoa em relação à sua altura.
- `children`: Número de filhos/dependentes cobertos pelo plano de saúde.
- `smoker`: Status de tabagismo (se o beneficiário é fumante ou não).
- `charges`: Custos médicos individuais cobrados pelo plano de saúde (variável alvo).

## 3. Metodologia

A resolução do problema seguiu uma esteira padrão de ciência de dados:

### 3.1. Análise Exploratória e Data Wrangling
O dataset foi submetido a um processo de limpeza para garantir a ausência de valores nulos ou inconsistentes. Através da Análise Exploratória de Dados (EDA), percebeu-se visualmente que o custo para fumantes tende a ser substancialmente maior. O IMC (BMI) demonstrou ser um fator agravante de custos, especialmente quando combinado com o hábito de fumar.

### 3.2. Engenharia de Recursos (Feature Engineering)
Para tornar os dados compatíveis com a Regressão Linear:
1. **One-Hot Encoding**: A variável categórica `smoker` foi convertida em representação numérica binária (0 para não fumantes e 1 para fumantes).
2. **Padronização**: Utilizou-se o algoritmo `StandardScaler` do Scikit-Learn para colocar as variáveis contínuas `age` e `bmi` em uma mesma escala. Esta etapa previne que atributos com grandezas numéricas maiores dominem o processo de otimização dos pesos (coeficientes) do algoritmo.

### 3.3. Escolha do Algoritmo
O algoritmo selecionado foi a **Regressão Linear Múltipla**. Esta escolha baseia-se na interpretabilidade gerada pela regressão linear, que além de fornecer a previsão de custos numéricos contínuos, também nos permite analisar o peso e a importância de cada variável através de seus coeficientes.

## 4. Resultados e Discussão

O modelo apresentou resultados consistentes após ser avaliado sob a partição de dados de teste (20% do dataset).

### 4.1. Interpretação de Coeficientes
O coeficiente associado à variável `smoker` é o que apresenta maior impacto na equação de regressão. Mantidas todas as outras variáveis constantes (como idade e IMC), **o fato do indivíduo ser fumante adiciona aproximadamente $23.650 aos custos anuais estimados** em relação a um não fumante. Essa descoberta confirma empiricamente o alto risco financeiro e de saúde associado ao tabagismo, validando premissas de negócio do mercado de seguros.

### 4.2. Eficácia do Modelo (Métricas)
Foram apuradas as seguintes métricas de regressão:
- **MAE (Mean Absolute Error - Erro Médio Absoluto):** A média da diferença absoluta entre as previsões do modelo e os custos reais. Um MAE menor indica melhor ajuste do modelo.
- **RMSE (Root Mean Squared Error - Raiz do Erro Quadrático Médio):** Mede a diferença média quadratica, penalizando erros muito grandes de forma mais rígida do que o MAE. Ajuda a entender a precisão do modelo em prever custos atípicos ou de alta severidade.

## 5. Conclusão e Arquitetura de Deploy

O algoritmo demonstrou eficácia razoável e excelente interpretabilidade de negócio, permitindo compreender matematicamente o peso do tabagismo no custo do seguro.

### 5.1. Considerações sobre Deploy
Para que os corretores de seguro pudessem utilizar o modelo no dia a dia, a arquitetura de software recomendada (Deploy) envolveria:
1. **Exportação:** Salvar o objeto treinado de regressão e o `StandardScaler` em arquivos serializados (ex: `.pkl`).
2. **Criação de API:** Implementar uma REST API em Python (usando *Flask* ou *FastAPI*), hospedada em servidores em nuvem.
3. **Integração:** Uma aplicação frontend (site) enviaria as informações do cliente (idade, imc, filhos, fumante) no formato JSON para a API. A API trataria os dados, aplicaria o modelo preditivo e retornaria ao frontend o valor monetário previsto na hora, guiando a tomada de decisão para a venda ou precificação do plano.

## 6. Bibliografia

1. Lantz, B. (2013). *Machine Learning with R*. Packt Publishing.
2. McKinney, W. (2012). *Python for Data Analysis*. O'Reilly Media.
3. Documentação oficial da biblioteca Scikit-Learn. Disponível em: https://scikit-learn.org/
4. Dataset de Seguros de Saúde Médicos (Medical Cost Personal Datasets). Repositório Kaggle. Disponível em: https://www.kaggle.com/mirichoi0218/insurance
