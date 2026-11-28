<img src="./banner.svg" alt="Isabel Azar de Holanda, Cientista de Dados e IA" width="100%">

<br>

Biomédica e cientista de dados. Construo soluções de Machine Learning, NLP e Visão Computacional, do dado bruto até a entrega.

**Brasília/DF** · Híbrido, remoto ou presencial · **Aberta a oportunidades imediatas**
[LinkedIn](https://www.linkedin.com/in/isabel-azar/) · [E-mail](mailto:isabelazarholanda@gmail.com)

---

## Sobre

Biomédica que trocou o jaleco pelo Python, mas manteve o rigor do laboratório. Aplico o mesmo cuidado analítico que tinha com amostras biológicas para transformar dados em decisões, com foco em saúde e cidades inteligentes. Atualmente faço a Residência em IA do Instituto de Pesquisas Eldorado (com a UnB), atuando em Backend e Engenharia de Dados no EconoMIA.

| Finalista | Residente | Escala | Resultado |
|:---:|:---:|:---:|:---:|
| **ITU 2026**<br>Track 3 | **IA**<br>Instituto Eldorado | **2,26M**<br>registros analisados | **67%**<br>recall em inadimplência |

**Como eu trabalho**

- Parto do problema, não da ferramenta.
- Valido hipóteses e métricas antes de concluir, como aprendi na ciência.
- Penso em quem vai usar a solução e participo das decisões do projeto, não só da implementação.

---

## Projetos selecionados

### DynaHeat-BSB
**Finalista do ITU AI and Space Computing Challenge 2026 (Track 3).** Edge AI que mapeia onde o calor extremo e a vulnerabilidade social se sobrepõem em Brasília, apoiando decisões de intervenção pública (ODS 11). Desenvolvido individualmente.

```mermaid
flowchart LR
    A["Imagens Landsat 8/9<br/>banda térmica TIRS"] --> B["Temperatura de superfície<br/>e índices NDVI e NDBI"]
    B --> D["Cruzamento espacial<br/>calor x vulnerabilidade"]
    C["Dados de IDH"] --> D
    D --> E["Classificador<br/>Random Forest"]
    E --> F["Áreas prioritárias<br/>para intervenção"]
    E --> G["Container Docker (Edge AI)<br/>alertas só em limiares críticos"]
    classDef n stroke:#7B68EE,stroke-width:1.5px
    class A,B,C,D,E,F,G n
```

`Python` `Landsat 8/9` `Random Forest` `Docker`

---

### Analisador Inteligente de Reclamações
Pipeline de NLP para classificar reclamações do Consumidor.gov.br entre resolvidas e não resolvidas, combinando embeddings, modelos clássicos de ML e LLM com saída estruturada e validada. Projeto em equipe.

```mermaid
flowchart LR
    A["Reclamações<br/>Consumidor.gov.br"] --> B["Limpeza e<br/>pré-processamento"]
    B --> C["Embeddings<br/>BERTimbau"]
    C --> D["Modelos clássicos<br/>de ML"]
    C --> E["Busca semântica"]
    E --> F["LLM<br/>Gemini 2.5 Flash"]
    D --> G["Resposta estruturada<br/>validada com Pydantic"]
    F --> G
    G --> H["Interface<br/>Streamlit"]
    classDef n stroke:#7B68EE,stroke-width:1.5px
    class A,B,C,D,E,F,G,H n
```

`Python` `BERTimbau` `Sentence-Transformers` `Gemini` `Pydantic` `Streamlit`

---

### Pipeline com Arquitetura Medallion
Pipeline de dados em camadas, com foco em qualidade, rastreabilidade e preparação dos dados para análises e Machine Learning.

```mermaid
flowchart LR
    A["Fontes<br/>de dados"] --> B["Bronze<br/>ingestão"]
    B --> C["Silver<br/>limpeza e transformação"]
    C --> D["Gold<br/>consumo analítico"]
    D --> E["Análises e<br/>Machine Learning"]
    classDef n stroke:#7B68EE,stroke-width:1.5px
    class A,B,C,D,E n
```

`Azure Databricks` `Python` `SQL` `ETL`

---

### Outros projetos

| Projeto | Descrição | Stack |
|---|---|---|
| **EconoMIA** | Assistente de IA para compras domésticas. Atuo em Backend e Engenharia de Dados: APIs, pipelines de ingestão, bases de conhecimento, recuperação semântica e arquitetura multiagentes. Residência em IA, em equipe. | `FastAPI` `RAG` `Embeddings` |
| **Predição de Inadimplência** | 2,26 milhões de empréstimos (Lending Club), 4 experimentos comparativos e recall de 67% na classe inadimplente, validado em conjunto independente. | `XGBoost` `SMOTE` `CRISP-DM` |
| **Reconhecimento de Exercícios** | Visão computacional em tempo real: pose, ângulos articulares e contagem de repetições por máquina de estados. Em equipe. | `OpenCV` `MediaPipe` |
| **Segmentação de Estudantes do ENEM** | Aprendizado não supervisionado para identificar perfis de participantes. Em equipe. | `PCA` `Clustering` |
| **Sistema Relacional para Seguradora** | Modelagem com 8 tabelas normalizadas e integridade referencial. | `SQL` `MySQL` |
| **Via Láctea da Estatística** | App educacional para análise estatística e visualização de dados astronômicos. Em equipe. | `Tkinter` `PIL` |

---

## Stack

| Área | Tecnologias |
|---|---|
| Linguagens | Python, R, SQL |
| Análise de dados | Pandas, NumPy, Matplotlib, Orange Data Mining, CRISP-DM |
| Machine Learning | Scikit-learn, XGBoost, Random Forest, Gradient Boosting, SVM, Naive Bayes, MLP, K-Means, DBSCAN, PCA, Apriori, SMOTE |
| NLP e IA Generativa | BERTimbau, Sentence-Transformers, TF-IDF, embeddings, RAG, LLMs (Gemini API), Pydantic, Streamlit |
| Visão Computacional | OpenCV, MediaPipe Pose |
| Sensoriamento remoto | Landsat 8/9, NDVI, NDBI |
| Engenharia de Dados | Databricks, Arquitetura Medallion, ETL, PyMuPDF, MySQL, PostgreSQL, MongoDB |
| Backend e DevOps | FastAPI, Docker, Git/GitHub |
| Cloud e Segurança | AWS (S3, EC2), Linux, Kali Linux |
| Metodologias | Scrum, Kanban, reprodutibilidade de experimentos |

---

## Formação e certificações

**Formação**

- Residência em Inteligência Artificial, Instituto de Pesquisas Eldorado com UnB (ago/2026 a abr/2027, em andamento)
- Pós-graduação em Data Science e Inteligência Artificial, SENAC DF
- Pós-graduação em Imunologia e Microbiologia, FSG
- Bacharelado em Biomedicina, IESB
- Tecnólogo em Análise e Desenvolvimento de Sistemas (início em fevereiro de 2027)

**Certificações e conquistas**

- Finalista, ITU AI and Space Computing Challenge 2026 (Track 3)
- Hackers do Bem: Resposta a Incidentes e Forense Digital (80h) e Formação Fundamental (96h)
- Santander Bootcamp: Ciência de Dados com Python (DIO)
- Luizalabs: Desenvolvimento Back-end com Python (DIO)
- Scrum Fundamentals Certified

---

<p align="center">
<a href="https://www.linkedin.com/in/isabel-azar/">LinkedIn</a> ·
<a href="mailto:isabelazarholanda@gmail.com">E-mail</a> ·
<a href="https://github.com/iAiBel">GitHub</a>
</p>
