# bibliographic-analysis-tool

Este repositório contém os artefatos de pesquisa desenvolvidos no âmbito do BPM Research Lab – UFRGS.

🇧🇷 Português

📌 Contexto de Pesquisa

Esse repositório possui um projeto de pesquisa academico conluido desenvolvido no **BPM Research Lab da Universidade Federal do Rio Grande do Sul (UFRGS).**
- Pesquisadora: Leticia Naomi Asano
- Orientadora: Profa. Dra. Lucineia Heloisa Thom
- Laboratório: BPM Research Lab – UFRGS

A pesquisa investiga indicadores de performance através de uma análise bibliométrica. Para realizar a análise, o código presente nesse repositório foi desenvolvido, incluindo as ferramentas de extração de dados, análise de performance e science maping.

📋 Visão Geral
Este repositório contém 3 pastas principais. Em biliographic_analysis_on_indicators, o código foi adaptado especialmente para a pesquisa em indicadores e não pode ser reaporveitado. Em articles, temos os artigos que foram usados na pesquisa. Finalmente em biliographic_analysis_tool disponibilizamos a aplicação de análise bibliometrica em versão genérica, que pode ser reaproveitada por outros pesquisadores para realizar análise bibliométrica.

📂 Directory Structure

```text
bibliographic-analysis-tool/
├── articles/           # Contains the articles used during the research on the performance indicators
│
├── biliographic_analysis_on_indicators/
│   └── analysis
|           └── performance_analysis.py     # File with the code that runs performance analysis. Here we can upload the TestSet.xlsx file to see graphics.
|           └── science_mapping.py          # File with the code that runs science mapping. Here we can upload the TestSet.xlsx file to see graphics.
│   └── architecture
|           └── architecture.png
|           └── architecture.puml
│   └── data
|           └── .DS_Store
|           └── data_preparation.py          # File that extracts metadata using crossref API
│   └── lib/                                 # Content is the same as the lib specified bellow
│   └── TestSet.xlsx                         # Contains test data to see the graphics
│   └── .DS_Store
│   └── app.py                               # App that runs the Streamlit file
│   └── requirementes.txt    
│
├── biliographic_analysis_on_indicators/
│   └── analysis
|           └── performance_analysis.py     # File with the code that runs performance analysis. Here we can upload the allMetadata.xlsx file to see graphics.
|           └── qualitative_analysis.py     # File with the code that runs qualitative analysis. Here we can upload the modelsFiltered.xlsx file to see graphics.
|           └── science_mapping.py          # File with the code that runs science mapping. Here we can upload the allMetadata.xlsx file to see graphics.
│   └── architecture
|           └── architecture.png
|           └── architecture.puml
│   └── data
|           └── .DS_Store
|           └── data_preparation.py          # File that extracts metadata using crossref API
│   └── data_samples
|           └── .DS_Store
|           └── allMetadata.xlsx             # Contains the metadata that was used to produce the research
|           └── modelsFiltered.xlsx          # Contains the models on performace indicators extracted by the LLM          
│   └── lib/                                 # Content is the same as the lib specified bellow
│   └── modelos/
|           └── .DS_Store
|           └── get_models.py                #Contains the code used for extracting text from the articles using LLM
│   └── .DS_Store
│   └── app.py                               # App that runs the Streamlit file
│   └── requirementes.txt    
│
├── lib/                                     # Configuration files for used libraries
|    └── bindings
|           └── utils.js
|    └── tom-select
|           └── tom-select.complete.min.js
|           └── tom-select.css
|    └── vis-9.1.2
|           └── vis-network.css
|           └── vis-network.min.js
|
├── .DS_Store
├── README.md
└── LICENSE
```

🚀 Instalação Local: bibliographic-analysis-tool
1 - Para rodar a aplicação é necessário Python 3 ou superior
2 - Instalar Streamlit e as dependencias
```text
pip install -r requirements.txt
```
3 - Clonar a pasta bibliographic-analysis-tool
4 - Abrir o terminal onde a pasta foi clonada e rodar o streamlit, usando o path absoluto do arquivo app.py do seu computador:
```text
python3 -m streamlit run localnoseucomputador/bibliographic-analysis-tool/app.py
```
5 - O link deve abrir automaticamente no broweser. Alternativamente, acessar o endereço **http://localhost:8501/**

🚀 Instalação Local: biliographic_analysis_on_indicators
O processo de instalação é idêntico, a única diferença é o repositório clonado: **biliographic_analysis_on_indicators**  

⚙️ Como executar: bibliographic-analysis-tool
Aba **Data Preparation**
 - É necessário ter um excel com dados de citações a serem completos através da crossref api. 
 - Para ter extrair o DOI, as citações precisam ter título. Para extrair outros dados, precisam de DOI
 - Atualmente, os dados que podem ser extraídos são: DOI, Title, Author, Publication Year, Article References, Times Cited, Publisher, Abstract, Language.
 - Para extrair os dados, o excel deve ter uma coluna com o nome do dado a ser extraído, que deve ser exatamente igual aos citados anteriormente, em qualquer ordem.
 - ATENÇÃO: a extração leva bastante tempo, principalmente se os dados forem numerosos.

Aba **Performance Analysis**
- É necessário ter um excel com dados de citação a serem analisados
- Os dados obrigatórios são: Title, Publication Year, Times Cited, DOI, Author
- As colunas contendo esses dados devem ter exatemente esses títulos
- Para teste é possível usar os arquivos disponibilizados: TestSet.xlsx ou allMetadata.xlsx que contém os dados usados na pesquisa de indicadores
- Após fazer o upload do Excel, basta visualizar os dados

Aba **Science Mapping**
- É necessário ter um excel com dados de citação a serem analisados
- Os dados obrigatórios são: Title, DOI, Author, Article References
- As colunas contendo esses dados devem ter exatemente esses títulos
- Para teste é possível usar os arquivos disponibilizados: TestSet.xlsx ou allMetadata.xlsx que contém os dados usados na pesquisa de indicadores
- Após fazer o upload do Excel, basta visualizar os dados

Aba **Qualitative Analysis** (apenas a pasta biliographic_analysis_on_indicators)
Essa aba é restrita aos dados da pesquisa de indicadores de performance.
Para visualizar os dados, basta fazer o upload do arquivo modelsFiltered.xlsx


⚖️ Dados e Ética
Este projeto segue as diretrizes do laboratório:

Scripts e datasets destinados exclusivamente para uso educacional e de pesquisa.
Redistribuição ou uso comercial não permitidos sem autorização prévia.
Ao utilizar este código, cite o BPM Research Lab – UFRGS.
