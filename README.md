# Análise Comparativa de Métodos Ensemble em Machine Learning

> **Objetivo:** Investigar se a combinação de modelos (Ensemble) supera o desempenho de algoritmos utilizados individualmente em diferentes cenários de dados.


##  Sobre Ensemble Methods

Métodos de Ensemble (ou *Ensemble Learning*) são técnicas que criam múltiplos modelos e os combinam para produzir melhores resultados. Os métodos de conjunto geralmente produzem soluções mais precisas do que um único modelo teria.

Os principais tipos abordados neste projeto são:
* **Voting/Averaging:** Combinação de previsões por votação majoritária (classificação) ou média (regressão).
* **Stacking:** Treinamento de um meta-modelo para aprender como melhor combinar as previsões de modelos base.
* **Boosting:** Treinamento sequencial onde cada modelo tenta corrigir os erros do anterior (ex: Gradient Boosting).
* **Bagging:** Treinamento paralelo em subconjuntos de dados (ex: Random Forest).

---

##  Projetos Analisados

### 1. Predicting Movie Rental Durations 
* **Tipo:** Regressão.
* **Problema:** Prever o número de dias que um cliente ficará com um DVD alugado.
* **Cenário:** Dados com relações que podem não ser estritamente lineares.
* **Comparação:**
    * *Isolados:* Linear Regression, Lasso, Ridge.
    * *Ensemble:* Gradient Boosting Regressor, Stacking Regressor (empilhando Lasso e Ridge).
* **Resultado:** O **Stacking** mostrou uma redução significativa no RMSE (Erro Médio Quadrático) em comparação aos modelos lineares isolados, provando que a combinação de modelos simples pode capturar padrões que um modelo linear sozinho perde.

### 2. What Makes a Good Book? 
* **Tipo:** Regressão.
* **Problema:** Prever o preço de livros com base em avaliações, categorias e características textuais.
* **Comparação:**
    * *Isolados:* Linear Regression, Lasso.
    * *Ensemble:* Gradient Boosting.
* **Resultado:** O **Gradient Boosting** obteve o melhor desempenho (menor RMSE), mas com uma margem muito pequena sobre a Regressão Linear Simples. Isso indicou que as *features* criadas tinham uma relação predominantemente linear com o preço, sugerindo que nem sempre a complexidade computacional do Ensemble vale a pena se o ganho for marginal.

### 3. Facial Recognition with Supervised Learning 
* **Tipo:** Classificação.
* **Problema:** Identificar rostos (dataset "Faces in the Wild" - Arnold Schwarzenegger vs. Outros) após redução de dimensionalidade (PCA).
* **Comparação:**
    * *Isolados:* Logistic Regression, SVM (RBF), KNN.
    * *Ensemble:* Voting Classifier, Stacking Classifier.
* **Resultado:** Enquanto o SVM individual teve um ótimo desempenho capturando padrões complexos, os métodos de **Ensemble (Voting e Stacking)** ofereceram a solução mais robusta, equilibrando os pontos fortes de cada classificador e reduzindo a variância do erro.

---

## Metodologia

Para garantir uma comparação justa, o seguinte fluxo foi adotado em todos os experimentos:

1.  **Pré-processamento:** Limpeza de dados, *feature engineering* e normalização (StandardScaler).
2.  **Modelagem Base:** Treinamento de modelos individuais com validação cruzada.
3.  **Otimização:** Uso de `RandomizedSearchCV` ou `GridSearchCV` para encontrar hiperparâmetros ideais.
4.  **Implementação de Ensemble:** Construção de pipelines de Boosting, Voting ou Stacking usando `sklearn`.
5.  **Avaliação:** Comparação de métricas (RMSE para regressão, Acurácia/F1-Score para classificação) nos dados de teste.

---

## Principais Conclusões

O experimento respondeu à pergunta central: **"Misturar métodos é melhor que usá-los individualmente?"**

1.  **Sim, na maioria das vezes:** Métodos de Ensemble (especialmente Stacking e Boosting) tendem a reduzir o *overfitting* e a variância, resultando em modelos mais generalistas e precisos.
2.  **O "Custo" da Complexidade:** No caso do projeto dos livros, o ganho de performance foi mínimo. Isso ensina que, se o problema for simples ou linear, um modelo complexo de Ensemble pode ser um "canhão para matar uma mosca".
3.  **Poder do Stacking:** Empilhar modelos fracos ou lineares (como no projeto de filmes) pode criar um preditor final extremamente forte, superando as limitações individuais de cada algoritmo base.

---

**Autor:** [Seu Nome]
*Baseado nos estudos da trilha de Machine Learning do DataCamp.*
