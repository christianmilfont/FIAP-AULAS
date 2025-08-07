# Aprendizado (Explicações da Fiap, livros e conteúdos a parte)
### Repo para colocar as matérias e seus conteúdos!
- Disruptive Architectures: IoT, IOB & Generative IA

## Foco em aprender cada detalhe de POO e melhorar minha gestão de projetos pessoais e academicos 
- Para isso, leituras e anotações em suas respectivas branches!


## IA´s 
- IA = Consciência
- IA tradicional:
  ```
  VAR --> | CÓD | --> RES
  ```

- IA supervisionada:
  ```
  VAR/REF --> | MATEMATICA | --> COD
  ```

- Existe o Analógico e Digital: E eles são definidos por uma referencia, assim como funciona o ECG, que detecta por meio de uma referencia se é um ECG saudavel ou não saudavel
  ```
  Grafico ECG (Sinal de sensor) --> | i.a | --> ECG saudavel
  ```

- Referancia sequencial = Label Encode
- Referencia Binaria = One Hot Encode

- O label encode funciona como uma classificação a partir de uma referencia sendo 1 ou 2
- O 1 sendo saudavel e o 2 sendo não saudavel
- Já o OneHot Encode, transforma o numero em binario, nesse caso o 1 se torna 0 para a maquina entender, e o 2 se torna 1.
- Ja com o sinal nós precisamos tratar nossa referencia utilizando parte do calculo da Senoide, pegando o Periodo:
  ```
  T = 1/F
  ```
- Já que o sinal bruto imprime os batimentos de forma sem ser separado, utilizamos esse calculo para obter as informações importantes que seria a Amplitude e Frequencia

### Sintese de fala?
- Antes mesmo do sinal ser passado por uma IA, o sinal bruto passa por um bloco chamado de EDA, que seria Analise Exploratoria dos Dados
- Trasnformar os dados brutos em dados limpos
  
---
## Todos eles são algoritmos de aprendizado de máquina (machine learning), usados para classificação ou regressão, dependendo do caso. Vou explicar o que são, como funcionam em alto nível, suas vantagens/desvantagens, e onde são mais usados.

## 1. Árvore de Decisão (Decision Tree)
O que é:
Um modelo que divide os dados com base em perguntas binárias (sim/não), criando uma estrutura em forma de árvore.

### Como funciona:
Cada nó da árvore faz uma decisão baseada em uma variável.

O caminho da raiz até a folha define uma regra de classificação ou previsão.

### Vantagens:
Fácil de interpretar.

Funciona bem com dados categóricos e numéricos.

Pouco pré-processamento.

#$# Desvantagens:
Pode overfitar (ajustar demais aos dados de treino).

Sensível a pequenas mudanças nos dados.

### Usos comuns:
Diagnósticos médicos, decisões financeiras, sistemas especialistas.
---
## 2. MLP – Perceptron Multicamadas (Multilayer Perceptron)
O que é:
Um tipo de rede neural artificial com pelo menos uma camada oculta.

### Como funciona:
Cada neurônio emite um valor com base na entrada e pesos (com função de ativação).

Aprende com retropropagação do erro (backpropagation).

### Vantagens:
Pode modelar padrões não-lineares complexos.

Muito flexível.

### Desvantagens:
Precisa de mais dados e processamento.

Mais difícil de interpretar.

Requer ajuste de muitos hiperparâmetros.

### Usos comuns:
Reconhecimento de padrões, previsão de séries temporais, classificação de imagens.
---
## 3. Random Forest
O que é:
Um conjunto de árvores de decisão (ensemble) que votam em conjunto.

### Como funciona:
Cria várias árvores com subconjuntos aleatórios dos dados (e features).

A previsão final é por votação da maioria (classificação) ou média (regressão).

### Vantagens:
Menos propenso a overfitting que uma árvore só.

Alta precisão.

Robusto a outliers e dados faltantes.

### Desvantagens:
Mais lento para prever.

Menos interpretável que uma única árvore.

### Usos comuns:
Detecção de fraudes, análise de crédito, bioinformática.
---
## 5. KNN – K-Nearest Neighbors
O que é:
Algoritmo de classificação baseado na proximidade com os vizinhos mais próximos.

### Como funciona:
Para um ponto novo, olha os K exemplos mais próximos no conjunto de treino.

Classifica com base na maioria das classes entre os vizinhos.

### Vantagens:
Simples e fácil de implementar.

Não precisa de modelo treinado.

### Desvantagens:
Lento em grandes conjuntos de dados.

Sensível à escala das variáveis.

### Usos comuns:
Recomendação, reconhecimento facial, sistemas de diagnóstico.
---
## 6. Naive Bayes
O que é:
Classificador probabilístico baseado no Teorema de Bayes, assumindo independência entre atributos.

### Como funciona:
Calcula a probabilidade posterior de cada classe com base nos atributos observados.

### Vantagens:
Muito rápido.

Funciona bem com texto (ex: spam, análise de sentimentos).

Funciona bem mesmo com poucos dados.

### Desvantagens:
A suposição de independência raramente é verdadeira.

Pode ter baixa acurácia se as variáveis forem muito correlacionadas.

### Usos comuns:
Classificação de texto, spam filters, análise de sentimentos.

### Tabela Comparativa Rápida:
  ```
| Algoritmo         | Interpretação | Complexidade | Lida com Não-linearidade | Pré-processamento |
| ----------------- | ------------- | ------------ | ------------------------ | ----------------- |
| Árvore de Decisão | Alta          | Média        | Parcialmente             | Baixo             |
| MLP (Rede Neural) | Baixa         | Alta         | Sim                      | Alto              |
| Random Forest     | Média         | Alta         | Sim                      | Médio             |
| KNN               | Alta          | Baixa        | Parcialmente             | Médio             |
| Naive Bayes       | Média         | Baixa        | Não                      | Baixo             |

  ```


