# Agentic Vectorial Graph RAG System

## Description

Ce dépôt contient une solution RAG (Retrieval-Augmented Generation) combinant trois paradigmes complémentaires : agentique, vectoriel et graphe de connaissances. Le système permet d'ingérer des documents, d'indexer des embeddings, de récupérer des passages pertinents et d'orchestrer des agents pour des requêtes complexes.

## Architecture du projet

Arborescence principale et rôle des dossiers :

- `backend/` : API backend et services.
	- `Dockerfile` : image Docker pour le backend.
	- `requirements.txt` : dépendances Python.
	- `app/` : application FastAPI (ou équivalent).
		- `main.py` : point d'entrée de l'API.
		- `core/` : configuration et utilitaires centraux.
		- `models/` : définitions des modèles métiers / Pydantic.
		- `routers/` : routes/points d'API (agent, graph, query, vectorial).
		- `services/` : services métiers (agent_service, embedding_service, retrieval_service, etc.).

- `frontend/` : interface utilisateur (Vite + React).
	- `package.json`, `vite.config.js` : config frontend.
	- `src/` : code source React (pages, composants, services API).

- `data/` : fichiers de données et caches utiles au RAG.
	- `8_cleaned_for_RAG.txt` : corpus source.
	- `cached_chunks.json`, `cached_embeddings.npy` : cache d'embeddings et chunks.
	- `faiss_index/` : index FAISS et métadonnées.

- `k8s/` : manifests Kubernetes pour déployer backend et frontend.

## Diagramme d'architecture

```mermaid
graph TB
    subgraph Frontend["🎨 Frontend (Vite + React)"]
        UI["Interface Utilisateur"]
        Pages["Pages: Agentic, Vectorial, Graph, Query"]
        API_Client["Services API (api.js)"]
    end
    
    subgraph Backend["⚙️ Backend (FastAPI)"]
        Main["main.py"]
        Routers["Routers"]
        Router_Agent["agent.py"]
        Router_Graph["graph.py"]
        Router_Query["query.py"]
        Router_Vectorial["vectorial.py"]
        
        Services["Services Métier"]
        Agent_Svc["agent_service.py"]
        Embed_Svc["embedding_service.py"]
        Retrieval_Svc["retrieval_service.py"]
        Graph_Svc["graph_service.py"]
        Chunk_Svc["chunking_service.py"]
        LLM_Svc["llm_service.py"]
        Profiler["document_profiler.py"]
    end
    
    subgraph Data["💾 Data & Index"]
        Corpus["8_cleaned_for_RAG.txt"]
        Chunks["cached_chunks.json"]
        Embeddings["cached_embeddings.npy"]
        KG["knowledge_graph.json"]
        FAISS["faiss_index/"]
        Cache_Q["q_table.json"]
        Profiler_Cache["profiler_cache.json"]
    end
    
    subgraph External["🌐 Ressources Externes"]
        LLM["LLM API (OpenAI, etc.)"]
        Embedding_API["Embedding API"]
    end
    
    UI -->|HTTP/REST| API_Client
    API_Client -->|Requêtes| Main
    Main --> Routers
    
    Routers --> Router_Agent & Router_Graph & Router_Query & Router_Vectorial
    
    Router_Agent --> Agent_Svc
    Router_Graph --> Graph_Svc
    Router_Query --> Retrieval_Svc
    Router_Vectorial --> Embed_Svc
    
    Agent_Svc --> Retrieval_Svc & LLM_Svc & Graph_Svc
    Retrieval_Svc --> Embed_Svc & Chunk_Svc
    Embed_Svc --> FAISS & Embeddings
    Chunk_Svc --> Chunks
    Graph_Svc --> KG
    
    Corpus --> Chunk_Svc
    Profiler --> Profiler_Cache
    
    LLM_Svc -->|Appel API| LLM
    Embed_Svc -->|Appel API| Embedding_API
    
    Pages -->|Affichage| UI
    
    style Frontend fill:#e1f5ff
    style Backend fill:#f3e5f5
    style Data fill:#fff3e0
    style External fill:#f1f8e9
```

## Flux général

1. Ingestion des documents depuis `data/`.
2. Pré-traitement et découpage en « chunks » (`services/chunking_service.py`).
3. Calcul d'embeddings et stockage dans `cached_embeddings.npy` et `faiss_index`.
4. Services de récupération (`retrieval_service`) exposés par l'API backend.
5. Orchestration via agents (`agent_service`) combinant retrieval + LLM pour répondre aux requêtes.
6. Interface utilisateur dans `frontend/` pour interagir avec les agents et visualiser le graphe.



## Installation & Exécution (local)

Pré-requis : Python 3.8+, Node 16+, Docker (optionnel).

Backend (local, virtuel env) :

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
# Lancer l'API (uvicorn attendu)
uvicorn backend.app.main:app --reload --host 0.0.0.0 --port 8000
```

Backend (Docker) :

```powershell
cd backend
docker build -t rag-backend .
docker run -p 8000:8000 rag-backend
```

Frontend (dev) :

```powershell
cd frontend
npm install
npm run dev
```

Frontend (build) :

```powershell
npm run build
npm run preview
```

## Déploiement Kubernetes

Les manifests se trouvent dans `k8s/` :

- `backend-deployment.yaml` : déploiement et service pour le backend.
- `frontend-deployment.yaml` : déploiement et service pour le frontend.

Adapter les images Docker et les variables d'environnement avant déploiement.

Exemple de déploiement :

```powershell
kubectl apply -f k8s/backend-deployment.yaml
kubectl apply -f k8s/frontend-deployment.yaml
```

## Points importants / Données

- Les assets volumineux et les index (FAISS) sont stockés dans `data/faiss_index`.
- Les caches d'embeddings permettent d'éviter des recomputations coûteuses.

## Contribution

Contributions bienvenues — merci d'ouvrir une issue pour discuter des changements majeurs. Pour une contribution rapide :

1. Fork du dépôt
2. Créer une branche feature/bugfix
3. Ouvrir une Pull Request avec description et tests si possible

## Licence

Ce projet est fourni sous licence MIT — ajustez selon vos besoins.

