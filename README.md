<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0077B5&height=200&section=header&text=Caio%20Henrique&fontSize=70&animation=fadeIn&fontAlignY=35" width="100%" />

  <h3>Cientista de Dados & Inteligência Artificial</h3>

  <p>
    <a href="https://caiohenri99.github.io/Portfolio/">
      <img src="https://img.shields.io/badge/Portfólio-0077B5?style=for-the-badge&logo=googlechrome&logoColor=white" />
    </a>
    <a href="https://www.linkedin.com/in/caio-henrique7">
      <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
    </a>
    <a href="https://www.instagram.com/caioandrade.ai">
      <img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" />
    </a>
    <a href="mailto:infinit.dev7@gmail.com">
      <img src="https://img.shields.io/badge/E--mail-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
    </a>
  </p>
</div>

---

### Sobre mim

Desenvolvo sistemas e aplico soluções de Inteligência Artificial para resolver problemas reais de empresas, da automação de processos à tomada de decisão baseada em dados. Meu foco é unir tecnologia e objetivo de negócio: **entender o gargalo, desenhar a solução e entregar resultado mensurável.**

- 💼 Atualmente sou **Analista de Dados** no escritório **MRA Advogados e Associados**, aplicando IA à rotina jurídica.
- 🎓 Cursando **Tecnólogo em Ciência de Dados e Inteligência Artificial** na **PUC Goiás** (2024 – 2027).
- 🔭 Interesses: Visão Computacional, IA Generativa e LLMs, Automação de Processos e Análise de Dados para Negócios.
- 📍 Goiânia, GO - aberto a oportunidades.

---

### 💼 Experiência

#### ⚖️ Analista de Dados — MRA Advogados e Associados *(mai/2026 – atual)*
* Análise de dados e desenvolvimento de **soluções de IA aplicadas à rotina jurídica** do escritório.
* **Automação de processos** e organização de informações para apoiar a tomada de decisão.
* Construção de **métricas e relatórios** para acompanhamento de desempenho e produtividade.

#### 📺 Estagiário em Análise de Dados — TV Anhanguera *(fev/2025 – mai/2026)*
* **Relatórios de audiência em tempo real** para decisões imediatas da equipe de programação.
* Gestão de **dados consolidados de audiência**, garantindo a precisão das métricas e a validação do desempenho histórico da grade.
* **Liderança técnica em projeto de dados** para otimizar os horários das chamadas promocionais por perfil socioeconômico (classes A–E).
* Aplicação de **ferramentas de IA** para gerar insights e melhorar processos internos.

---

### 📂 Projetos em destaque

#### 🚦 [Detecção e Classificação de Placas de Trânsito](https://github.com/CaioHenri99/aed-visao-placas-transito)
*Sistema de visão computacional que recebe uma foto de câmera veicular e devolve onde está cada placa de trânsito e qual é, pelo código do CONTRAN. Projeto Integrador de Visão Computacional — PUC Goiás (2026/2), equipe de 5 pessoas.*
* **Tecnologias:** Python, YOLO26s (Ultralytics), PyTorch, OpenCV, ONNX Runtime.
* **Resultado:** F1 de detecção de **0,713** contra 0,108 da linha de base clássica (PDI por cor e forma), encontrando **229 de 263 placas** no teste (mAP50 de 0,736).
* **Pronto para uso:** modelo exportado para ONNX com saída idêntica ao PyTorch, script de inferência para imagem, pasta ou vídeo e classe `DetectorPlacas` reutilizável. Roda em CPU; em GPU T4, passa de 30 imagens por segundo.

#### 👁️ The Eye — Monitoramento de Notícias de Goiás em Tempo Real *(repositório privado da equipe)*
*Projeto da primeira turma de Ciência de Dados e IA da PUC Goiás em parceria com a TV Anhanguera: monitora continuamente os portais de notícia de Goiás (a partir do [Atlas da Notícia](https://atlas.jor.br/)), coleta matérias no ritmo de cada veículo (até a cada 15 min) e exibe em uma aplicação web aberta o que está em evidência nas cidades do estado — encurtando o tempo entre o fato e a redação.*
* **Tecnologias:** Python, PostgreSQL, Requests, Feedparser (RSS/Atom), Trafilatura, spaCy (PLN), Pandas, Nominatim (OpenStreetMap), API do Atlas da Notícia.
* **Meu papel:**
  * **Banco de dados PostgreSQL:** modelagem, criação e gerenciamento da base que sustenta a coleta contínua, as histórias agrupadas e as séries históricas (comparativos semanais por tema, entidade, cidade e veículo).
  * **Módulo "Em Alta":** detecção horária de assuntos em pico — destaca entidades citadas por **5+ veículos em 24h** com volume **≥ 3× acima da média da semana anterior** (normalizada pelo volume diário para evitar viés de fim de semana), filtrando cópias de agência e menções desconexas.
  * **Módulo "Histórias" e Alertas:** agrupamento de notícias sobre o mesmo fato entre veículos diferentes, com disparo automático de alerta quando **3+ veículos publicam em até 4h**, além de análise histórica.
  * **Arquitetura e documentação:** análise de aderência das fontes de dados, desenho do pipeline de coleta e documentação técnica.

#### 🚀 Velo — Planejador Financeiro com IA *(repositório privado — demo sob pedido)*
*Aplicação de controle financeiro que integra LLMs para categorizar gastos automaticamente e gerar estratégias de orçamento personalizadas.*
* **Tecnologias:** Python, Gemini API, Firebase, JavaScript.
* **Impacto:** substitui planilhas manuais por categorização automática de transações e orientação financeira em tempo real.

#### 🌩️ [Predição de Eventos Extremos — Clima Espacial com ML](https://github.com/CaioHenri99/Predicao-Eventos-Extremos)
*Modelo de deep learning para prever eventos extremos de clima espacial — ondas de calor solar e tempestades geomagnéticas —, desenvolvido para o VII Desafio de Ciência de Dados da PUC Goiás.*
* **Tecnologias:** Python, TensorFlow/Keras (LSTM), Pandas, NumPy.
* **Dados:** séries históricas da NASA e da NOAA.
* **Meu papel:** coleta de dados, pipeline de pré-processamento, treinamento e ajuste de hiperparâmetros, avaliação dos resultados (RMSE).
* **Contexto:** projeto em equipe (5 pessoas) apresentado no X Congresso de Ciência, Tecnologia e Inovação da PUC Goiás.

<details>
<summary><b>Outros projetos</b></summary>

- 🎬 [Sistema de Recomendação de Filmes](https://github.com/CaioHenri99/Sistema_de_Recomendacao) — filtragem baseada em conteúdo combinada com score de popularidade.
- 📈 [VIII Desafio de Ciência de Dados — Investe.AI](https://github.com/CaioHenri99/VIII-Desafio_Investe.AI)
- 🤖 [Chatbot com a API do Gemini](https://github.com/CaioHenri99/Chatbot-Gemini-API)

</details>

---

### 🛠️ Tecnologias e Ferramentas

| Categoria | Tecnologias |
| :--- | :--- |
| **IA & Machine Learning** | ![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=flat&logo=scikit-learn&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=flat&logo=TensorFlow&logoColor=white) ![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=flat&logo=Keras&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=flat&logo=PyTorch&logoColor=white) |
| **Visão Computacional** | ![YOLO](https://img.shields.io/badge/YOLO-Ultralytics-111F68?style=flat&logo=ultralytics&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-%235C3EE8.svg?style=flat&logo=OpenCV&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat&logo=onnx&logoColor=white) |
| **IA Generativa & LLMs** | ![Gemini API](https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat&logo=googlegemini&logoColor=white) ![Google AI Studio](https://img.shields.io/badge/Google%20AI%20Studio-4285F4?style=flat&logo=google&logoColor=white) |
| **Dados & BI** | ![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=flat&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/numpy-%23013243.svg?style=flat&logo=numpy&logoColor=white) ![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=flat&logo=Matplotlib&logoColor=black) ![Seaborn](https://img.shields.io/badge/Seaborn-%234479A1.svg?style=flat&logo=Seaborn&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-%23FE4B4B.svg?style=flat&logo=Streamlit&logoColor=white) ![Excel](https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white) |
| **Bancos de Dados** | ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=flat&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=flat&logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/sqlite-%2307405e.svg?style=flat&logo=sqlite&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat&logo=firebase&logoColor=black) |
| **Desenvolvimento & Ferramentas** | ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=flat&logo=javascript&logoColor=%23F7DF1E) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=flat&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white) ![VS Code](https://img.shields.io/badge/Visual%20Studio%20Code-0078d7.svg?style=flat&logo=visual-studio-code&logoColor=white) |

---

### 📊 Estatísticas do GitHub

<div align="center">
  <img height="180em" src="https://github-readme-stats-fast.vercel.app/api?username=caiohenri99&show_icons=true&theme=dark&include_all_commits=true&count_private=true&locale=pt-br"/>
  <img height="180em" src="https://github-readme-stats-fast.vercel.app/api/top-langs/?username=caiohenri99&layout=compact&theme=dark&locale=pt-br"/>
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=caiohenri99&theme=dark&locale=pt_BR" alt="Sequência de contribuições no GitHub" />
</div>

---

### 📫 Vamos conversar?

- **E-mail:** [infinit.dev7@gmail.com](mailto:infinit.dev7@gmail.com)
- **LinkedIn:** [Caio Henrique](https://www.linkedin.com/in/caio-henrique7)
- **Instagram:** [@caioandrade.ai](https://www.instagram.com/caioandrade.ai)
- **Portfólio:** [caiohenri99.github.io/Portfolio](https://caiohenri99.github.io/Portfolio/)
