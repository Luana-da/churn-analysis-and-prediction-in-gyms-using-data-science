# 💪 Predição de Churn em Academias: Identificando Clientes em Risco com Machine Learning

Este repositório apresenta um estudo completo de análise de churn em uma academia norte-americana. O trabalho é conduzido em um notebook Jupyter (`notebook.ipynb`) que contém todos os passos, desde a ingestão dos dados até a construção e avaliação de um modelo preditivo.

## Estrutura do repositório

- `notebook.ipynb`: Notebook principal com a análise de dados, visualizações e modelagem.
- `gym_churn_us.csv`: Arquivo CSV com o conjunto de dados original (membros da academia e histórico de cancelamento).
- `README.md`: Documentação que você está lendo.

## Descrição do conjunto de dados

O dataset contém informações sobre membros da academia, incluindo:

- Demografia (idade, gênero)
- Tipo de associação e tempo de contrato
- Histórico de presença e uso de serviços
- Indicador binário de churn (1 = cancelou, 0 = permaneceu)

Esses dados permitem explorar padrões e construir modelos que identifiquem clientes em risco de desistência.

## Objetivos do projeto

1. **Exploração de dados (EDA)**: entender a distribuição das variáveis, detectar valores ausentes e classes desbalanceadas.
2. **Engenharia de características**: transformação de variáveis categóricas e criação de novos atributos relevantes.
3. **Modelagem**: treinar e comparar diferentes algoritmos de classificação (por exemplo, árvore de decisão, regressão logística, random forest).
4. **Avaliação**: usar métricas como acurácia, precisão, recall e AUC-ROC para medir desempenho.
5. **Conclusões**: identificar fatores que mais influenciam o churn e propor ações de retenção.

## Uso do notebook

1. **Pré-requisitos**: instale Python 3.8 ou superior e configure um ambiente virtual.
2. **Instalar dependências**:
   ```bash
   pip install -r requirements.txt
   ```
   *(se o arquivo for criado; em alternativa, instale manualmente as bibliotecas listadas abaixo)*
3. **Executar**:
   - Abra `notebook.ipynb` em Jupyter, JupyterLab ou VS Code.
   - Execute as células na ordem, ajustando parâmetros conforme necessário.
   - Visualize gráficos e resultados diretamente no notebook.

## Dependências principais

- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- plotly (opcional, para gráficos interativos)

## Possíveis extensões

- Construir dashboards com Streamlit ou Dash
- Testar outros algoritmos de classificação (XGBoost, LightGBM)
- Realizar validação cruzada mais elaborada
- Implantar o modelo em um serviço web

## Licença

Este projeto está sob a licença MIT. Sinta-se à vontade para reutilizar ou adaptar o código.

## Contato

Caso tenha dúvidas ou sugestões, entre em contato:

- **E-mail**: seu.email@exemplo.com
- **GitHub**: [seu_usuario](https://github.com/seu_usuario)

---

*Boa análise!*