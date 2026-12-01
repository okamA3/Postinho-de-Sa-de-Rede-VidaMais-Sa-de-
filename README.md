<div align="center">

# 🏥 Análise de Atendimento e Fluxo de Triagem

### Rede VidaMais Saúde · Coordenação Clínica · Tema 02

*Diagnóstico estatístico de tempo de espera, perfil demográfico, sazonalidade horária e desfechos clínicos*

<br>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

[📄 Ler o relatório completo (PDF)](Relatorio_Tecnico_VidaMais_Saude_v2.pdf) · [📓 Abrir o notebook](Desafio__1_.ipynb)

</div>

---

## 📑 Sumário

- [🎯 Pergunta de negócio](#-pergunta-de-negócio)
- [📊 Resultados em números](#-resultados-em-números)
- [🔎 Principais descobertas](#-principais-descobertas)
- [📈 Galeria de gráficos](#-galeria-de-gráficos)
- [🗂️ Dados](#️-dados)
- [🧪 Metodologia](#-metodologia)
- [💡 Recomendações](#-recomendações)
- [🚀 Como executar](#-como-executar)
- [📁 Estrutura do repositório](#-estrutura-do-repositório)
- [⚠️ Limitações](#️-limitações)
- [🔭 Próximos passos](#-próximos-passos)
- [👥 Autores](#-autores)

---

## 🎯 Pergunta de negócio

A Coordenação Clínica da Rede VidaMais Saúde recebeu reclamações de demora no Postinho de Saúde.

> **A demora é generalizada ou está concentrada em perfis, horários ou protocolos específicos?**

Para responder, analisamos **42.000 atendimentos** (01/01/2025 a 31/07/2026), cruzando tempo de espera com classificação de risco, convênio, desfecho, idade e horário de chegada.

---

## 📊 Resultados em números

<div align="center">

| 🧮 Atendimentos | ⏱️ Média | 📍 Mediana | 🔝 P90 | 📉 Desvio padrão | 🟢🔵 Verde + Azul |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **42.000** | **63,40 min** | **51 min** | **133 min** | **51,79 min** | **55,4%** dos atendimentos |

</div>

> 💥 **Verde + azul = 55,4% dos atendimentos, mas 79,9% de todo o tempo de espera acumulado.**

### ⏱️ Espera por nível de triagem

| Nível | Atendimentos | Média | Mediana | P90 | Máx. | % do tempo total de espera |
|---|---:|---:|---:|---:|---:|---:|
| 🔴 Vermelho · Emergência | 768 | 1,73 min | 0 min | 5 min | 13 min | 0,0% |
| 🟠 Laranja · Muito urgente | 3.318 | 8,06 min | 7 min | 17 min | 38 min | 1,0% |
| 🟡 Amarelo · Urgente | 14.631 | 34,64 min | 34 min | 56 min | 98 min | 19,0% |
| 🟢 Verde · Pouco urgente | 16.934 | 69,62 min | 69 min | 107 min | 177 min | 44,3% |
| 🔵 Azul · Não urgente | 6.349 | 149,47 min | 150 min | 222 min | 358 min | 35,6% |

---

## 🔎 Principais descobertas

<table>
<tr>
<td width="50%" valign="top">

### 🎯 A média engana
O desvio padrão de 51,79 min (**CV de 81,7%**) mostra que quase ninguém espera "cerca de 1 hora". A média mistura cinco realidades muito diferentes.

</td>
<td width="50%" valign="top">

### 🟢🔵 A demora está nos casos de baixo risco
A mediana do azul é de **150 min**, com picos de **358 min**. Emergências são rápidas e previsíveis.

</td>
</tr>
<tr>
<td valign="top">

### 🕐 Não existe horário de pico
Chegadas variam de 1.640 (4 h) a 1.827 (12 h) por hora. A espera média oscila só entre 61,77 e 65,45 min. O problema parece **estrutural**, não de turno.

</td>
<td valign="top">

### 🤝 Equidade entre convênios e desfechos
SUS, convênio e particular ficam entre **62,7 e 63,5 min** de média. O tempo de espera também é igual entre alta, encaminhamento, internação e evasão.

</td>
</tr>
<tr>
<td valign="top">

### 🚶 Evasão proporcional
7,0% dos pacientes (2.926) abandonam o atendimento, em taxa **quase igual em todos os níveis**. A espera de quem evadiu (62,74 min) é igual à dos demais, então os dados **não** apontam a espera como causa.

</td>
<td valign="top">

### 🚨 Atenção às emergências
Pelos tempos de referência de Manchester, **42%** dos vermelhos e **35%** dos laranjas esperaram acima do alvo. Os valores absolutos são pequenos, mas pedem auditoria.

</td>
</tr>
</table>

---

## 📈 Galeria de gráficos

<details open>
<summary><b>⏱️ 1. Tempo de espera por nível de triagem</b></summary>
<br>
<div align="center">
<img src="docs/img/fig1_tempo_triagem.png" width="780" alt="Boxplot do tempo de espera por nível de triagem">
</div>
</details>

<details>
<summary><b>🧹 2. Idade por convênio: antes e depois do saneamento</b></summary>
<br>
<div align="center">
<img src="docs/img/fig2_idade_convenio.png" width="820" alt="Boxplot de idade por convênio, base bruta e saneada">
</div>
</details>

<details>
<summary><b>📊 3. Proporção de desfechos por nível de triagem</b></summary>
<br>
<div align="center">
<img src="docs/img/fig3_desfechos.png" width="780" alt="Barras empilhadas de desfechos por triagem">
</div>
</details>

<details>
<summary><b>🩺 4. Sintomas nos protocolos verde e azul</b></summary>
<br>
<div align="center">
<img src="docs/img/fig4_sintomas.png" width="720" alt="Volume de atendimentos por sintoma principal">
</div>

> ℹ️ Este gráfico faz parte do relatório, mas não é gerado pelo código do notebook.
</details>

<details>
<summary><b>🕐 5. Chegadas e espera média por hora do dia</b></summary>
<br>
<div align="center">
<img src="docs/img/fig5_hora.png" width="800" alt="Chegadas por hora e tempo médio de espera">
</div>
</details>

<details>
<summary><b>🔥 6. Mapa de calor: dia da semana × hora do dia</b></summary>
<br>
<div align="center">
<img src="docs/img/fig6_heatmap.png" width="850" alt="Mapa de calor de atendimentos">
</div>
</details>

---

## 🗂️ Dados

| 📦 Base | 🔢 Registros | 🧱 Colunas | 📝 Conteúdo |
|---|---:|---:|---|
| `atendimentos.csv` | 42.000 | 8 | Um registro por atendimento |
| `pacientes.csv` | 10.500 | 6 | Cadastro mestre dos pacientes |

- 🔗 Integração por `paciente_id` (*left join*), resultando em **42.000 linhas × 13 colunas**.
- ✅ Zero valores nulos e zero registros órfãos (10.304 pacientes únicos atendidos).
- 🏷️ Variáveis principais: `nivel_triagem`, `tempo_espera_min`, `tipo_convenio`, `desfecho`, `data_hora_chegada` e `data_nascimento`.
- 🧪 **Base sintética**, criada por um script gerador para fins de estudo.

> 📌 Os arquivos CSV **não estão incluídos** neste repositório.

<details>
<summary><b>🧹 Inconsistência detectada e tratada: idades negativas</b></summary>
<br>

O gerador sorteou datas de nascimento até agosto/2026 e as combinou, de forma aleatória, com atendimentos de 2025. Resultado: **663 registros (1,58%) com idade de −1 ou −2 anos**.

- Esses registros foram removidos **apenas** das análises de idade (restam **41.337**).
- As análises de tempo de espera usam todos os 42.000 atendimentos.
- Perfil etário após o saneamento: média de 38,91 anos, mediana de 36, Q1 = 15, Q3 = 59, de 0 a 94 anos.

</details>

---

## 🧪 Metodologia

```mermaid
flowchart LR
    A[📥 Carga das bases] --> B[🔗 Merge por paciente_id]
    B --> C[🕒 Conversão de datas e cálculo da idade]
    C --> D[🧹 Saneamento das idades negativas]
    D --> E[📐 Estatísticas descritivas]
    E --> F[🔀 Cruzamentos: triagem, convênio, desfecho, hora]
    F --> G[📈 Visualizações]
    G --> H[💡 Recomendações]
```

1. 📥 Carga e descrição das duas tabelas.
2. 🔗 Integração por `paciente_id` e conversão de datas.
3. 🎂 Idade no dia do atendimento: `(data_hora_chegada − data_nascimento) // 365,25`.
4. 📐 Média, mediana, moda, desvio padrão, variância e amplitude de `tempo_espera_min`, globais e por triagem.
5. 🔀 Cruzamentos com convênio, desfecho, hora do dia e dia da semana.
6. 📈 Visualizações interativas com Plotly.

---

## 💡 Recomendações

| # | 💊 Ação | 🎯 Racional |
|:-:|---|---|
| 1 | **Fluxo rápido (*fast-track*) para verde e azul** | 79,9% do tempo de espera está nesses dois níveis |
| 2 | **Painéis de previsão de espera e teleorientação para azuis**, além de registrar o momento da desistência | Melhora a experiência e permite testar se a espera causa a evasão |
| 3 | **Auditoria de vermelhos e laranjas acima do alvo**, com alertas aos 75% do tempo limite para amarelos, idosos e crianças | 42% dos vermelhos e 35% dos laranjas passaram do tempo de referência |
| 4 | **Revisão da classificação de risco** para dor no peito e falta de ar | Há mais de 4 mil casos dessas queixas classificados como baixo risco |

---

## 🚀 Como executar

O notebook foi desenvolvido no **Google Colab** e lê os arquivos de `/content/`.

```bash
# 1. Clone o repositório
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd SEU-REPOSITORIO

# 2. Instale as dependências
pip install pandas numpy seaborn matplotlib plotly jupyter

# 3. Abra o notebook
jupyter notebook Desafio__1_.ipynb
```

Antes de executar, coloque `atendimentos.csv` e `pacientes.csv` na pasta esperada. Em ambiente local, ajuste os caminhos `/content/...` nas células de carga.

> ☁️ **No Colab:** faça upload do notebook, envie os dois CSVs para `/content/` e execute as células em ordem.

---

## 📁 Estrutura do repositório

```text
📦 SEU-REPOSITORIO
 ┣ 📓 Desafio__1_.ipynb                          # Código: carga, saneamento, estatísticas e gráficos
 ┣ 📄 Relatorio_Tecnico_VidaMais_Saude_v2.pdf    # Relatório técnico final
 ┣ 📂 docs
 ┃ ┗ 📂 img                                      # Gráficos usados neste README
 ┗ 📝 README.md
```

---

## ⚠️ Limitações

- 🧪 **Base sintética:** padrões muito uniformes (sintomas, desfechos, horários) podem não refletir a operação real.
- 🕳️ **Variáveis ausentes:** não há escala de profissionais, leitos, tempo de consulta nem horário de desistência. Por isso, "gargalo de capacidade" é hipótese, não fato.
- 📏 **Tempos de referência:** a comparação com Manchester (imediato, 10, 60, 120 e 240 min) é indicativa e deve ser trocada pelo protocolo institucional.

---

## 🔭 Próximos passos

- [ ] Analisar a relação entre idade e tempo de espera
- [ ] Simular o impacto do *fast-track* na espera de verdes e azuis
- [ ] Coletar dados de escala e do momento da desistência
- [ ] Auditar a classificação de risco em queixas de maior gravidade

---

## 👥 Autores

**Grupo 2**

| 👤 | Nome |
|:-:|---|
| 🧑‍💻 | Diogo Vinícius |
| 🧑‍💻 | Gabriel F |
| 👩‍💻 | Thais P |
| 👩‍💻 | Silvana T |

<div align="center">

<br>

*Feito com 💙 e muitos boxplots*

</div>
