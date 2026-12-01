# Ultimate RAG Bootcamp

Nederlandstalige aantekeningen en voorbeelden voor het leren werken met Retrieval-Augmented Generation (RAG) op basis van de Udemy-cursus *Ultimate RAG Bootcamp*. De repository bevat theorie over RAG, handleidingen voor het opzetten van een lokale AI-omgeving met Anaconda, Ollama, Qwen en Nomic Embed Text, en een notebook als startpunt voor data-ingestion.

## Doel van de repository

Deze bootcamp-gids leert stap voor stap hoe je een RAG-oplossing kunt begrijpen en lokaal kunt opzetten. De materialen combineren:

- theorie over Retrieval-Augmented Generation;
- prompt engineering, fine-tuning en RAG;
- embeddings, chunks, vector databases, retrieval en generation;
- een lokale omgeving met Ollama en Qwen;
- experimenten met LangChain, LangGraph en data-ingestion.

## Inhoud

| Bestand of map | Beschrijving |
| --- | --- |
| [requirements.txt](requirements.txt) | Python-afhankelijkheden voor de RAG-experimenten |
| [notes/1-installatie-anaconda.md](notes/1-installatie-anaconda.md) | Anaconda/Conda installeren en beheren op Linux |
| [notes/2-installatie-ollama-en-qwen.md](notes/2-installatie-ollama-en-qwen.md) | Ollama, `qwen2.5:3b` en `nomic-embed-text` lokaal installeren |
| [notes/3-rag-theorie.md](notes/3-rag-theorie.md) | Uitleg over RAG, prompt engineering en fine-tuning |
| [notes/4-data-ingestion.ipynb](notes/4-data-ingestion.ipynb) | Startpunt voor experimenten met data-ingestion in Jupyter Notebook |
| [src/ollama-test.py](src/ollama-test.py) | Python-script dat via de Ollama-bibliotheek een bericht naar `qwen2.5:3b` stuurt |
| [data/](data/) | Voorbeeldbestanden met tekst voor de data-ingestion-experimenten |
| [.gitignore](.gitignore) | Bestanden en mappen die Git niet moet opnemen |
| [LICENSE](LICENSE) | GNU General Public License v3.0 |

## Voorbeelddata

De map `data/` bevat twee tekstbestanden die in het data-ingestion-notebook worden gebruikt:

- `data/voorbeeld_1.txt` bevat *The Zen of Python* van Tim Peters.
- `data/voorbeeld_2.txt` bevat een Engelstalige uitleg over machine learning.

Het notebook maakt in eerste instantie zelf deze bestanden aan. Vervolgens demonstreert het hoe de tekst kan worden geladen in een standaard LangChain `Document` met `page_content` en `metadata`.

## Projectstructuur

```text
├── data/
│   ├── voorbeeld_1.txt
│   └── voorbeeld_2.txt
├── LICENSE
├── .gitignore
├── README.md
├── requirements.txt
├── notes/
│   ├── 1-installatie-anaconda.md
│   ├── 2-installatie-ollama-en-qwen.md
│   ├── 3-rag-theorie.md
│   └── 4-data-ingestion.ipynb
└── src/
    └── ollama-test.py
```

## Aan de slag

### Benodigdheden

* Linux
* Anaconda of Miniconda
* Python 3.11
* Ollama
* Het taalmodel `qwen2.5:3b`
* Het embeddingmodel `nomic-embed-text` (voor RAG-experimenten)
* Jupyter Notebook

Uitgebreide instructies vind je in [notes/1-installatie-anaconda.md](notes/1-installatie-anaconda.md) en [notes/2-installatie-ollama-en-qwen.md](notes/2-installatie-ollama-en-qwen.md).

### Repository ophalen

Kloon de repository via Git en ga naar de hoofdmap:

```bash
git clone https://github.com/FreddyMeijer/Ultimate-RAG-Bootcamp.git
cd Ultimate-RAG-Bootcamp
```

Voer de overige commando's vanuit de hoofdmap van de repository uit, tenzij in de handleiding expliciet anders wordt vermeld.

### 1. Python-omgeving instellen

Maak een aparte Conda-omgeving en installeer de Python-afhankelijkheden vanuit de hoofdmap van de repository:

```bash
conda create --name rag-bootcamp python=3.11
conda activate rag-bootcamp
pip install -r requirements.txt
pip install ollama
conda install jupyter
```

Met `pip install -r requirements.txt` installeer je alle pakketten die in `requirements.txt` staan. De Ollama-Python-bibliotheek installeer je apart, omdat die niet in dat bestand is opgenomen.

Jupyter installeer je in dezelfde actieve omgeving, zodat het notebook de Python-omgeving met de projectafhankelijkheden gebruikt.

### Python-afhankelijkheden

Het requirements-bestand bevat onder andere pakketten voor:

- LangChain, LangGraph en LangSmith-gerelateerde experimenten;
- vector databases met FAISS en ChromaDB;
- OpenAI- en Groq-integraties;
- embeddings met Hugging Face en sentence-transformers;
- het lezen van PDF-, Word-, CSV-, Excel- en andere gegevensbestanden;
- rank-bm25, Wikipedia, Pandas en Matplotlib;
- omgevingsvariabelen via `python-dotenv`.

Voor API-gebaseerde diensten kunnen afzonderlijke API-sleutels nodig zijn. Bewaar deze in een lokaal `.env`-bestand en commit dit bestand niet. `.env` wordt door het repository-`.gitignore` uitgesloten.

### 2. Ollama en modellen instellen

Installeer Ollama met de [handleiding voor de lokale AI-omgeving](notes/2-installatie-ollama-en-qwen.md) en zorg dat de Ollama-service actief is. Download daarna de modellen:

```bash
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

Controleer de geïnstalleerde modellen met:

```bash
ollama list
```

`qwen2.5:3b` is nodig voor het voorbeeldscript. `nomic-embed-text` is bedoeld voor RAG-experimenten.

### 3. Voorbeeldscript uitvoeren

Voer vanuit de hoofdmap van de repository het script uit:

```bash
python src/ollama-test.py
```

Het script maakt via de Ollama-bibliotheek verbinding met de lokale Ollama-service, stuurt het bericht "Hallo Qwen! Kun je mij helpen met mijn RAG Bootcamp?" naar `qwen2.5:3b` en toont het antwoord in de terminal.

Als Ollama niet bereikbaar is, controleer dan of de Ollama-service draait en of `qwen2.5:3b` met `ollama list` wordt weergegeven.

### 4. Data-ingestion notebook openen

Start Jupyter Notebook vanuit de hoofdmap van de repository:

```bash
jupyter notebook
```

Open in de Jupyter-interface `notes/4-data-ingestion.ipynb`. Dit notebook is het startpunt voor de data-ingestion-experimenten en wordt verder uitgewerkt.

Het notebook begint onder andere met:

- het maken van een LangChain `Document`;
- het toevoegen van `page_content` en metadata;
- het maken van twee voorbeeldtekstbestanden;
- het lezen van `.txt`-bestanden met een LangChain `TextLoader`;
- de omslag van ruwe data naar een documentstructuur die geschikt is voor een RAG-pipeline.

De notebook staat aan het begin van het data-ingestiononderwerp. De inhoudsopgave noemt daarnaast verdere onderwerpen, zoals Markdown, PDF, Word, CSV/Excel, JSON/XML, webscraping, databases, audio/video-transcripties, geavanceerde technieken en best practices.

## Onderwerpen in de aantekeningen

De [RAG-theorie](notes/3-rag-theorie.md) behandelt:

- de werking van Retrieval-Augmented Generation;
- het verschil tussen prompt engineering, fine-tuning en RAG;
- de core componenten document ingestion, query processing en generation;
- embeddings en de vectorruimte;
- het opknippen van documenten in chunks;
- retrieval, augmented context en enrichment;
- de voor- en nadelen van RAG.

De [Ollama-handleiding](notes/2-installatie-ollama-en-qwen.md) beschrijft daarnaast de installatie van Ollama, Qwen 2.5 3B en Nomic Embed Text, een voorbeeldprompt, modelbeheer en een voorbeeldarchitectuur voor een lokale RAG-assistent.
