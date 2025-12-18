# **Automação da análise de comportamento social animal utilizando Redes Neurais de Grafos.**

## **Introdução**

A análise do comportamento social animal é vital para a neurobiologia, mas a anotação manual de vídeos é um gargalo para pesquisadores. Este projeto utiliza o dataset da competição "MABe Challenge" (Kaggle) para classificar interações sociais entre camundongos utilizando dados de pose (esqueletos).

## **Metodologia**
**1. Modelagem em Grafos**

Os esqueletos dos animais foram modelados como grafos, onde a estrutura de conexão entre membros é invariante:

- **Nós:** Representam os membros (posição e velocidade).

- **Arestas Internas:** Conexões biológicas (esqueleto de um mesmo rato).

- **Arestas Externas:** Conexões entre nós de ratos diferentes para capturar a interação social.

**2. Arquitetura: ST-GCN (Spatial Temporal Graph Convolutional Networks)**

O modelo processa a estrutura espacial (grafo) e a variação temporal (movimento) simultaneamente.

Estrutura da Rede:

**1. Input:** [Batch, 2, 80, 14]

**2. ST-GCN Blocks (x3):** Extração de formas espaciais, padrões de movimento e comportamentos complexos.

**3. Global Pooling & Linear Layer:** Classificação final das categorias de interação.

**4. Nota Técnica:** Utilizamos a implementação de Kipf & Welling para GCN e convoluções 2D no eixo temporal.

## **Resultados Experimentais**

Devido à alta variância entre ambientes, o foco foi a performance individualizada por laboratório, atingindo uma acurácia média de 70%.

| Laboratório        | Nº de Ratos | Membros/Rato | Classes | Observação                               |
|--------------------|-------------|---------------|---------|-------------------------------------------|
| CRIM13             | 2           | 7             | 7       | Queda consistente de loss.                |
| CALMS21            | 2           | 7             | 7       | Treinamento longo (600 épocas).           |
| AdaptableSnail     | 4           | 18            | 7       | Alta complexidade de membros.             |
| BoisterousParrot   | 4           | 18            | 1       | Convergência rápida (classe única).       |
