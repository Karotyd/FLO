# CLAUDE.md — Contexte projet FLO

> Lis ce fichier en début de chaque session.

---

## Description du projet

**FLO** est un backend LLM local autonome et réutilisable.

Serveur FastAPI + llama-cpp-python qui :
- Charge des modèles GGUF avec gestion VRAM (GPU CUDA)
- Gère les sessions de chat persistantes (JSON)
- Expose une API SSE pour les réponses en streaming
- Intègre un routeur automatique vers le bon modèle
- Fournit une UI web de chat intégrée

Ce repo est le **socle technique** sur lequel d'autres projets peuvent se construire (ex : FLO-KB pour le knowledge management).

---

## Environnement

| Paramètre | Valeur |
|-----------|--------|
| OS | Windows 11 Pro |
| Python | 3.11.9 |
| GPU | RTX 3090 (24 Go VRAM) |
| CUDA | Activé (via llama-cpp-python 0.3.16) |
| Shell | bash (Git Bash / Unix syntax) |
| Venv | `venv/` à la racine du projet |

---

## Structure du projet

```
FLO/
├── main.py                  <- Point d'entrée FastAPI
├── models.json              <- Registre des modèles GGUF
├── requirements.txt         <- Dépendances
├── run_api.bat / run_api.ps1
├── .gitignore
├── CLAUDE.md                <- CE FICHIER
├── CHANGELOG.md
│
├── models/                  <- Fichiers GGUF (gitignored, symlinks)
├── venv/                    <- Environnement virtuel (gitignored)
├── logs/                    <- Logs applicatifs (gitignored)
├── data/sessions/           <- Sessions de chat (gitignored)
│
└── server/
    ├── __init__.py
    ├── config.py            <- Configuration centralisée
    ├── api/
    │   ├── chat.py          <- API chat (endpoints)
    │   └── test_services.py <- Tests des services
    ├── engine/
    │   ├── llm.py           <- Interface abstraite LLM
    │   ├── gguf_llm.py      <- Implémentation llama-cpp-python
    │   ├── model_manager.py <- Chargement/déchargement modèles
    │   └── factory.py       <- Création d'instances LLM
    ├── models/
    │   └── registry.py      <- Modèles Pydantic partagés
    ├── router/
    │   └── model_router.py  <- Routage automatique
    ├── services/
    │   ├── chat_service.py
    │   ├── session_service.py
    │   ├── stats_service.py
    │   └── buggy_export.py
    ├── storage/
    │   ├── base.py
    │   ├── json_storage.py
    │   └── models.py
    └── ui/
        ├── index.html       <- UI chat
        └── console.py
```

---

## Modèles GGUF

Source : `C:\Users\jouin\FLO GLOBAL\llm-manager\FLO_v0.5_WORK\models\`

| ID | Fichier | VRAM | Usage |
|----|---------|------|-------|
| `mistral-7b` | `Mistral-7B/mistral-7b-instruct-v0.2.Q4_K_M.gguf` | ~5 Go | Chat général, défaut |
| `guanaco-7b` | `Guanaco-7B/guanaco-7b-uncensored.Q4_K_M.gguf` | ~5 Go | Chat créatif |

Les fichiers GGUF sont des symlinks vers le dossier source (pas de duplication).

---

## Conventions

| Élément | Convention |
|---------|------------|
| Code | Anglais |
| Commentaires | Français |
| Docstrings | Français |
| Commits | Français |

---

## Commandes utiles

```bash
# Activer le venv
source venv/Scripts/activate

# Démarrer FLO
venv/Scripts/python.exe -m uvicorn main:app --reload --host 127.0.0.1 --port 8000

# Tester
curl http://127.0.0.1:8000/
```

---

## Projets basés sur FLO

| Projet | Description | Repo |
|--------|-------------|------|
| FLO-KB | Knowledge management + export Obsidian | [FLO-KB](https://github.com/Karotyd/FLO-KB) |
