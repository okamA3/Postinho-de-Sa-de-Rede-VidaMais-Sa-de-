# 🏥 Análise de Fluxo e Triagem em Atendimento Hospitalar

Este projeto foi desenvolvido com o objetivo de analisar dados de atendimentos e pacientes de uma unidade de saúde, identificando gargalos operacionais, perfis de pacientes, comportamento do tempo de espera e eficiência do protocolo de triagem (Protocolo de Manchester adaptado).

O projeto simula um cenário real de análise de dados em saúde pública/privada, utilizando técnicas de limpeza de dados, estatística descritiva e visualizações interativas.

---

## 🛠️ Tecnologias e Bibliotecas Utilizadas

* **Linguagem:** Python 3
* **Manipulação de Dados:** `pandas`, `numpy`
* **Visualização de Dados:** `plotly` (gráficos dinâmicos/interativos), `seaborn`, `matplotlib`
* **Ambiente:** Google Colab

---

## 📊 Etapas do Projeto & Desafios Superados

### 1. Limpeza e Integração de Dados (ETL)
* **Fusão de Bases:** União das tabelas de `atendimentos.csv` e `pacientes.csv` por meio da chave comum `paciente_id`.
* **Tratamento de Datas:** Conversão de strings para o formato nativo `datetime`.
* **Identificação de Inconsistência Crítica:** Detecção de 663 registros onde a idade do paciente resultava em valores negativos (ex: nascidos no futuro em relação ao atendimento). Criação de uma base limpa (`df_idade_valida`) garantindo integridade para análises demográficas.

### 2. Estatística Descritiva (Tempo de Espera)
Foram extraídas as métricas gerais de tempo de espera (em minutos):
* **Média Geral de Espera:** 63.4 minutos
* **Mediana:** 51.0 minutos
* **Desvio Padrão:** 51.79 minutos (indicando alta variabilidade no tempo de atendimento)
* **Tempo Máximo Registrado:** 358 minutos (quase 6 horas)

### 3. Análises e Insights Principais

* **Eficiência da Triagem:** O tempo de espera respeita perfeitamente as prioridades clínicas. Pacientes classificados como **vermelho** (emergência) esperam em média **1.73 minutos**, enquanto pacientes classificados como **azul** (não urgente) esperam em média **149.47 minutos**.
* **Relação Tipo de Convênio vs. Tempo de Espera:** Não há disparidade significativa no tempo de espera entre beneficiários do SUS (63.52 min), Convênio (63.39 min) ou Particular (62.72 min), sugerindo uma fila de espera puramente clínica.
* **Análise de Desfecho por Triagem:** Cerca de **71% a 73%** de todos os atendimentos resultam em alta hospitalar direta, independentemente do nível de triagem em que o paciente entrou.

---

## 📈 Visualizações Criadas

No projeto, desenvolvi os seguintes gráficos dinâmicos para facilitar a tomada de decisão da gestão hospitalar:

1. **Boxplot de Tempo de Espera por Triagem:** Com destaque para a linha de média geral e cores do protocolo de risco.
2. **Boxplot de Idades por Convênio:** Utilizando apenas dados consistentes para entender a faixa etária de cada tipo de cobertura médica.
3. **Gráfico de Barras Empilhadas (100%):** Proporção de desfecho clínico (alta, internação, encaminhamento ou não comparecimento) para cada nível de triagem.
4. **Gráfico de Duplo Eixo (Volume vs. Espera):** Análise por hora do dia (0h às 23h) permitindo correlacionar os picos de entrada de pacientes com a variação do tempo de espera.
5. **Heatmap (Mapa de Calor) de Ocupação:** Uma matriz cruzando os **Dias da Semana × Horas do Dia** para identificar com precisão cirúrgica quais são as janelas de maior pico (ex: segundas-feiras no período da manhã) para dimensionamento de escala de equipes de saúde.

---

## 💡 Aprendizados Adquiridos

* Tratamento prático de erros de geração de dados (valores de idades negativos).
* Desenvolvimento de gráficos interativos avançados de dois eixos e mapas de calor utilizando a biblioteca `plotly`.
* Aplicação de agrupamentos (`groupby`) e tabelas cruzadas (`crosstab`) para responder a perguntas de negócio.
```
