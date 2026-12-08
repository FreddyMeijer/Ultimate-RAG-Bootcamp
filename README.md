# Ultimate RAG Bootcamp

Nederlandstalig leermateriaal voor Retrieval-Augmented Generation (RAG). Deze
repository bevat RAG-theorie, installatie-instructies en een Jupyter Notebook
waarin data-ingestion en het opknippen van tekst worden uitgelegd en
uitgeprobeerd. Het project is bedoeld als leeromgeving: het is geen complete,
kant-en-klare RAG-applicatie.

## Inhoudsopgave

- [Repository-inhoud](#repository-inhoud)
- [Projectstructuur](#projectstructuur)
- [Wat je kunt leren](#wat-je-kunt-leren)
- [Voorbeelddata](#voorbeelddata)
- [Vereisten](#vereisten)
- [Installeren](#installeren)
- [Ollama instellen](#ollama-instellen)
- [Voorbeeldscript uitvoeren](#voorbeeldscript-uitvoeren)
- [Data-ingestion-notebook uitvoeren](#data-ingestion-notebook-uitvoeren)
- [Python-pakketten](#python-pakketten)
- [Licentie](#licentie)

## Repository-inhoud

| Pad | Beschrijving |
| --- | --- |
| [notes/1-installatie-anaconda.md](notes/1-installatie-anaconda.md) | Een Python/Conda-omgeving aanmaken en gebruiken |
| [notes/2-installatie-ollama-en-qwen.md](notes/2-installatie-ollama-en-qwen.md) | Ollama en de lokale modellen Qwen en Nomic Embed Text installeren |
| [notes/3-rag-theorie.md](notes/3-rag-theorie.md) | RAG, prompt engineering, fine-tuning, embeddings, chunks en retrieval |
| [notes/4-data-ingestion.ipynb](notes/4-data-ingestion.ipynb) | Voorbeelden voor het laden en verwerken van tekst, HTML en PDF, en het splitsen van data |
| [src/ollama-test.py](src/ollama-test.py) | Een eenvoudige Ollama-chat via `qwen2.5:3b` |
| [data/](data/) | Voorbeelddata in tekst-, HTML- en PDF-formaat |
| [requirements.txt](requirements.txt) | Python-afhankelijkheden voor de experimenten |
| [.gitignore](.gitignore) | Bestanden en mappen die Git niet moet bijhouden |

## Projectstructuur

```text
Ultimate-RAG-Bootcamp/
├── .gitignore
├── data/
│   ├── Group Psychology and The Analysis of The Ego.pdf
│   ├── The Notebooks of Leonardo Da Vinci.txt
│   ├── home.html
│   ├── voorbeeld_1.txt
│   └── voorbeeld_2.txt
├── notes/
│   ├── 1-installatie-anaconda.md
│   ├── 2-installatie-ollama-en-qwen.md
│   ├── 3-rag-theorie.md
│   └── 4-data-ingestion.ipynb
├── src/
│   └── ollama-test.py
├── LICENSE
├── README.md
└── requirements.txt
```

## Wat je kunt leren

- Wanneer prompt engineering, fine-tuning of RAG geschikt is;
- hoe documentdata wordt geladen en omgezet naar LangChain `Document`-objecten;
- hoe tekst wordt opgedeeld in chunks;
- hoe chunk-size, chunk-overlap en scheidingstekens het resultaat beïnvloeden;
- hoe HTML wordt ontdaan van HTML-tags;
- hoe een lokaal taalmodel via Ollama wordt aangeroepen;
- hoe embeddings en een vector database in een RAG-pipeline worden gebruikt.

## Voorbeelddata

De map [data/](data/) bevat de bestanden die in de voorbeelden worden gebruikt:

- `voorbeeld_1.txt`: *The Zen of Python*;
- `voorbeeld_2.txt`: een Engelstalige uitleg over machine learning;
- `The Notebooks of Leonardo Da Vinci.txt`: lange tekst die het notebook van Project Gutenberg downloadt;
- `home.html`: eenvoudige HTML voor het laden met een HTML-documentloader;
- `Group Psychology and The Analysis of The Ego.pdf`: PDF-voorbeeld voor `PyPDFLoader`.

Het notebook maakt de twee voorbeeldteksten opnieuw aan of werkt ze bij en
downloadt de Leonardo da Vinci-tekst. Die download vereist internettoegang.

## Vereisten

- Linux is de in de handleidingen gebruikte omgeving;
- Python 3.11;
- Conda, Anaconda of Miniconda;
- Jupyter Notebook;
- Ollama voor het lokale taalmodel.

Gebruik het materiaal in een eigen Conda-omgeving om versieconflicten met
andere Python-projecten te voorkomen.

## Installeren

Clone de repository en open de hoofdmap:

```bash
git clone https://github.com/FreddyMeijer/Ultimate-RAG-Bootcamp.git
cd Ultimate-RAG-Bootcamp
```

Maak vervolgens een Conda-omgeving aan:

```bash
conda create --name rag-bootcamp python=3.11
conda activate rag-bootcamp
```

Installeer de Python-afhankelijkheden en Jupyter:

```bash
python -m pip install -r requirements.txt
python -m pip install ollama notebook
```

De Ollama-Pythonbibliotheek staat niet in `requirements.txt`, daarom wordt
die apart geïnstalleerd. Voor uitgebreidere Conda-instructies zie
[notes/1-installatie-anaconda.md](notes/1-installatie-anaconda.md).

## Ollama instellen

Installeer Ollama en de modellen die in de voorbeelden worden gebruikt:

```bash
ollama pull qwen2.5:3b
ollama pull nomic-embed-text
```

Controleer de installatie en het bereikbare model:

```bash
ollama --version
ollama list
```

Voor een volledige lokale installatie-instructie, inclusief de Ollama-service,
zie [notes/2-installatie-ollama-en-qwen.md](notes/2-installatie-ollama-en-qwen.md).

## Voorbeeldscript uitvoeren

Start Ollama en voer vanuit de hoofdmap van de repository het voorbeeldscript
uit:

```bash
python src/ollama-test.py
```

Het script stuurt het volgende bericht naar `qwen2.5:3b`:

> Hallo Qwen! Kun je mij helpen met mijn RAG Bootcamp?

Als Ollama niet reageert, controleer dan of de service draait en of
`qwen2.5:3b` voorkomt in `ollama list`.

## Data-ingestion-notebook uitvoeren

Het notebook gebruikt `Path.cwd().parent / "data"` om de voorbeelddata te
vinden. Start Jupyter daarom vanuit de map `notes`:

```bash
cd notes
jupyter notebook 4-data-ingestion.ipynb
```

Het notebook behandelt onder meer:

- het aanmaken van een LangChain `Document`;
- `page_content` en `metadata`;
- het laden van tekstbestanden met `TextLoader`;
- het laden van meerdere bestanden met `DirectoryLoader`;
- tekstopschoning en character-based splitting;
- chunk-size en chunk-overlap;
- `CharacterTextSplitter` en `RecursiveCharacterTextSplitter`;
- het laden en verwerken van HTML en PDF-bestanden.

De inhoud is per onderwerp opgebouwd en kan als studienotitie worden uitgebreid.
Niet ieder concept uit de theorie is al in een uitvoerbare applicatie verwerkt.

## Python-pakketten

`requirements.txt` bevat onder andere ondersteuning voor:

- LangChain, LangGraph en LangSmith;
- FAISS en ChromaDB;
- OpenAI- en Groq-integraties;
- Hugging Face en sentence-transformers;
- PDF-, Word-, CSV-, Excel-, JSON- en XML-bestanden;
- webrequests, HTML, Pandas en Matplotlib;
- environmentvariabelen via `python-dotenv`.

API-gebaseerde integraties kunnen apart API-sleutels vereisen. Bewaar sleutels
in een lokaal `.env`-bestand; dit bestand wordt door `.gitignore` uitgesloten
van Git.

## Licentie

Dit project wordt verspreid onder de
[GNU General Public License v3.0](LICENSE).
