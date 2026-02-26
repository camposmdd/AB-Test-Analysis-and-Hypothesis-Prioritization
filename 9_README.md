# Decisões de Negócios Baseadas em Dados  

Este projeto tem como objetivo **priorizar hipóteses** de crescimento e **analisar os resultados de um teste A/B** para apoiar decisões estratégicas baseadas em dados.  

---

## 📊 Descrição dos Dados  

Os dados utilizados estão disponíveis nas tabelas a seguir (incluídas na pasta deste projeto):  

### 🔹 Tabela `Hypotheses` — hipóteses de crescimento  
- `Reach` — alcance estimado dos usuários (escala de 1 a 10)  
- `Impact` — impacto esperado nos usuários (escala de 1 a 10)  
- `Confidence` — nível de confiança na hipótese (escala de 1 a 10)  
- `Effort` — recursos necessários para testar a hipótese (escala de 1 a 10; quanto maior o valor, maior o esforço necessário)  

### 🔹 Tabela `orders_us` — pedidos realizados  
- `transactionId` — identificador único do pedido  
- `visitorId` — identificador do usuário que fez o pedido  
- `date` — data do pedido  
- `revenue` — valor do pedido  
- `group` — grupo do teste A/B ao qual o usuário pertence  

### 🔹 Tabela `visits` — visitas registradas  
- `date` — data  
- `group` — grupo do teste A/B  
- `visits` — número de visitas na data para o respectivo grupo  

📌 Observação: os dados foram **pré-processados no código**.  

---

## 🚀 Parte 1 — Priorização de Hipóteses  

O arquivo `hypotheses_us.csv` contém **9 hipóteses** com as métricas **Reach**, **Impact**, **Confidence** e **Effort**.  

Frameworks aplicados:  
- **ICE** (Impact × Confidence ÷ Effort)  
- **RICE** (Reach × Impact × Confidence ÷ Effort)  

👉 A comparação evidencia como a priorização varia de acordo com o método utilizado.  

---

## 🧪 Parte 2 — Análise de Teste A/B  

O teste A/B foi conduzido, e os resultados estão disponíveis nos arquivos:  
- `orders_us.csv`  
- `visitors_us.csv`  

A análise incluiu:  
- Receita acumulada por grupo  
- Tamanho médio acumulado dos pedidos por grupo  
- Diferença relativa no tamanho médio dos pedidos (Grupo B × Grupo A)  
- Taxa de conversão diária por grupo (pedidos ÷ visitas)  
- Diferença relativa na conversão cumulativa (Grupo B × Grupo A)  
- Percentis **95** e **99** do número de pedidos por usuário (detecção de outliers)  
- Gráfico de dispersão dos preços dos pedidos  
- Percentis **95** e **99** dos preços dos pedidos  
- Testes de significância estatística:  
  - Conversão (dados brutos e filtrados)  
  - Tamanho médio dos pedidos (dados brutos e filtrados)  

---

## 📌 Decisões e Recomendações  

Com base nos resultados do teste A/B:  

- 🔹 O **Grupo B** apresentou desempenho superior ao **Grupo A** em taxa de conversão, mesmo após a remoção de outliers.  
- 🔹 O **Grupo B** também superou o Grupo A em receita acumulada.  
- 🔹 Para o **valor médio dos pedidos**, ainda não há evidência estatística suficiente para afirmar que o Grupo B seja diferente do Grupo A.  

✅ **Decisão Final:** o teste pode ser encerrado e o **Grupo B deve ser considerado vencedor**.  

---
