# FLO — Backend LLM local

Backend léger pour servir des modèles GGUF en local avec GPU CUDA.

## Fonctionnalités

- **FastAPI** + streaming SSE
- **llama-cpp-python** avec accélération CUDA
- Multi-modèles GGUF avec gestion VRAM automatique
- Sessions de chat persistantes
- Routage automatique vers le modèle adapté
- UI web de chat intégrée

## Prérequis

- Python 3.11+
- GPU NVIDIA avec CUDA
- Modèles GGUF (non inclus)

## Installation

```bash
python -m venv venv
source venv/Scripts/activate  # Windows Git Bash
pip install -r requirements.txt
```

## Lancement

```bash
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

Ouvrir http://127.0.0.1:8000/ pour vérifier, ou http://127.0.0.1:8000/ui/ pour le chat.

## Projets basés sur FLO

- [FLO-KB](https://github.com/Karotyd/FLO-KB) — Knowledge management + export Obsidian
