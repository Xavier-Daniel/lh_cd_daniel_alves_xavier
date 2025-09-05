**🎬 Desafio de Ciência de Dados: Análise e Previsão do Mercado de Filmes 🎥**



**📝 Introdução**



Este projeto é a minha solução para o Desafio de ciência de Dados da Indicium. Meu papel foi atuar como um cientista de dados para o estúdio PProductions, analisando um banco de dados de filmes do IMDB, para gerar insights estratégicos e construir um modelo preditivo.



🎯 **Sobre o Projeto**



**O projeto foi dividido nas seguintes etapas principais para cumprir com os objetivos propostos:**



* **Análise Exploratória de Dados (EDA):** Uma exploração detalhada do dataset para entender as características das variáveis e as relações entre elas, como foco especial em notas, faturamento e número de votos.
* **Engenharia de Features:** Criação de novas variáveis a partir dos dados existentes para melhorar a performance do modelo preditivo.
* **Modelagem preditiva:** Desenvolvimento de modelos para prever a nota do IMDB, incluindo regressão Linear e Random Forest, com ajuste de hiperparâmetros via GridSearchCV.
* **Previsão de Exemplo:** Aplicação do modelo final para prever a nota de um filmes especifico fornecido no escopo do desafio.



🛠️ **Ferramentas e tecnologias**



**Este projeto foi desenvolvido utilizando as seguintes bibliotecas e tecnologias:**



**Python:** Linguagem de programação.

**Pandas:** Manipulação é análise de dados.

**NumPy:** Suporte e operações numéricas de alto desempenho.

**Matplotlib \& Seaborn:** Visualização e exploração de dados.

**Scikit-learn:** Construção e avaliação do modelo de machine learning.

**Pickle:** Serialização do modelo treinado.



▶️ **Como executar o projeto**



**Para replicar a análise e os resultados, siga os passos abaixo:**



1. Clone este repositório: https://github.com/Xavier-Daniel/lh\_cd\_daniel\_alves\_xavier.git para a sua máquina local.
2. Crie um ambiente virtual e ative-o (opcional, mas recomendado).
3. Instale todas as dependências necessárias executando o comando:

pip install -r requirements.txt

(requirements.txt esta disponível dentro da pasta do projeto)

4\. Abra o notebook ou o script principal, e execute as células na sequência.



* Na pasta "LH\_CD\_Daniel\_Alves\_Xavier", temos o arquivo "Relatorio\_respostas\_IMDB.pdf", no qual está as respostas das perguntas 2 e 3, além disso no próprio código essas perguntas são respondidas.
* Na pasta "LH\_CD\_Daniel\_Alves\_Xavier", temos o arquivo "code-datascience.ipynb", esse é nosso arquivo que contém todo nosso código.
* Na sub-pasta Modelos, temos o arquivo .pkl



📈 **Resultados**



A análise exploratória mostrou padrões importantes, como a relação entre número de votos, faturamento e notas do IMDB. O modelo Random Forest Regressor foi o que apresentou o melhor desempenho, com boa performance em termos de R²  e RMSE, sendo capaz de prever notas de novos filmes com resultados satisfatórios.

