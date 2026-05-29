# Apresentação do Seminário: Estimativa de Custos de Planos de Saúde Médicos

**Tempo Total Estimado:** 15 minutos (Divisão igualitária entre os 4 membros - Aprox. 3 a 4 minutos cada).
**Integrantes:** [NOME 1], [NOME 2], [NOME 3], [NOME 4]

---

## Membro 1: Introdução e Entendimento do Problema

**(Slide 1 - Capa)**
- Bom dia/Boa noite a todos. Somos o Grupo [NÚMERO DO GRUPO]. 
- Nosso projeto foca na Estimativa de Custos de Planos de Saúde Médicos.

**(Slide 2 - Problema de Negócio)**
- Qual é o problema real que queremos resolver? O setor de seguros precisa ser exato na precificação de seus planos. Um preço baixo dá prejuízo; um preço muito alto afasta clientes.
- Nosso objetivo é **prever o custo médico anual** individual para a seguradora com base em certas características pessoais.
- Selecionamos o dataset "Insurance" e focamos em 4 grandes variáveis preditoras: Idade, IMC (Índice de Massa Corporal), Número de filhos/dependentes, e se o cliente é Fumante ou não.

**(Slide 3 - Análise Exploratória - EDA)**
- Logo de início, observamos os dados. A maior parte das pessoas tem custos na faixa inferior a 15 mil dólares, mas temos valores extremos que chegam a mais de 60 mil.
- O dado mais claro que encontramos: A despesa é drasticamente diferente se a pessoa é fumante. Quase todos os valores altos pertencem a fumantes.

---

## Membro 2: Data Wrangling e Feature Engineering

**(Slide 4 - Preparação dos Dados)**
- Uma boa inteligência artificial precisa de bons dados. Passamos pela fase de Limpeza de Dados (Data Wrangling), garantindo que não havia falhas ou nulos.
- O modelo matemático não entende texto como "yes" ou "no" para fumantes. Portanto, aplicamos **Engenharia de Recursos (Feature Engineering)**.

**(Slide 5 - Transformações)**
- **One-Hot Encoding**: Transformamos a coluna de "fumante" para binária. Zero (0) para não-fumantes e Um (1) para fumantes.
- **Padronização**: Uma pessoa de 60 anos e um IMC de 30 parecem números normais, mas a escala de variação deles é diferente. Usamos o `StandardScaler` do Scikit-Learn para colocar a idade e o IMC numa mesma régua matemática. Isso é essencial para que o algoritmo não confunda as grandezas e dê o peso errado para uma variável só porque o número absoluto dela é maior.

---

## Membro 3: O Modelo e Interpretação dos Resultados

**(Slide 6 - O Algoritmo)**
- Escolhemos usar o algoritmo de **Regressão Linear Múltipla**. Por quê? Porque precisamos prever um valor contínuo (dinheiro) baseado em vários fatores simultâneos. Além disso, ela nos permite explicar *o porquê* do resultado.

**(Slide 7 - Demonstração no Notebook / Interpretação)**
*(Neste momento, demonstrar a execução do Jupyter Notebook brevemente)*
- Como vocês podem ver no código, separamos 80% dos dados para treinar a máquina e 20% para testar a precisão dela em dados invisíveis.
- O resultado principal não é apenas a previsão em si, mas a **Interpretação dos Coeficientes**. 
- O modelo concluiu matematicamente que a variável "Fumante" carrega o maior peso no nosso modelo. 
- *Impacto Prático:* Apenas pelo fato da pessoa responder "sim" para fumante, nosso modelo adiciona em média mais de $23.650 dólares na previsão de gasto em saúde dela no ano.

---

## Membro 4: Avaliação de Métricas e Arquitetura de Deploy

**(Slide 8 - Métricas de Erro)**
- Todo modelo erra, o importante é saber o quanto. Utilizamos duas métricas para apurar a eficácia:
  - **MAE (Erro Médio Absoluto)**: Mostra em média, em valor absoluto monetário, o quão distante estamos da realidade.
  - **RMSE (Raiz do Erro Quadrático Médio)**: É semelhante ao MAE, mas essa métrica "pune" erros muito grandes. O fato do nosso RMSE ser maior que o MAE indica que nosso modelo tem certa dificuldade pontual com valores extremamente atípicos do plano de saúde.

**(Slide 9 - Como isso funciona na vida real? - Deploy)**
- Mas como usaríamos isso na empresa? A **Arquitetura de Software** sugerida é:
  1. Exportamos o código treinado de forma compactada (arquivos .pkl).
  2. Subimos este cérebro matemático para a nuvem dentro de uma API REST (criada com Flask ou FastAPI em Python).
  3. Assim, quando o corretor de seguros jogar os dados do cliente no aplicativo da empresa (celular ou web), o aplicativo consulta nossa API na nuvem e recebe na mesma hora o preço exato que o seguro deve cobrar para cobrir os riscos desse cliente.

**(Slide 10 - Encerramento)**
- Desta forma, unimos análise estatística de dados de saúde à viabilidade de engenharia de software em um produto real. Agradecemos a atenção!
