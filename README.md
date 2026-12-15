<div align="center">

<img src="assets/banner.svg" alt="Anti-Agent — Agente IA Local-First" width="100%" />

![Version](https://img.shields.io/badge/version-1.6%20Quantum-blueviolet?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-1.22+-00ADD8?style=flat-square&logo=go&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

</div>

**Anti-Agent** es un asistente de IA semi-autónomo pensado para correr **en tu propia máquina**. Se conecta a modelos locales (LM Studio, Ollama) o en la nube, recuerda sesiones anteriores mediante memoria persistente y ejecuta comandos de forma aislada dentro de contenedores Docker.

---

## Arquitectura

<p align="center">
  <img src="assets/architecture.svg" alt="Arquitectura de Anti-Agent" width="100%" />
</p>

---

## Características

- **Multi-Proveedor (`provider: "auto"`):** Detecta automáticamente backends locales (**LM Studio**, **Ollama**) o usa proveedores cloud (**OpenAI**, **Gemini**, **Anthropic**, **DeepSeek**, **Minimax** o cualquier endpoint compatible con OpenAI).
- **Memoria Persistente ([Engram](https://github.com/Gentleman-Programing/Engram)):** Impulsada por Engram (por *Gentleman-Programing*). Almacena decisiones y contexto en SQLite con búsqueda FTS5, grafo de entidades, *decay* automático y consolidación asíncrona.
- **Ejecución en Sandbox Docker:** Todos los comandos corren aislados (`--network=none`, `--memory=512m`, `--cpus=1.0`, `--cap-drop=ALL`). Si Docker no está disponible, la ejecución se deshabilita sin hacer fallback al host.
- **Bucle de Evolución:** Incluye **PRM Scorer** (evalúa respuestas), **Skill Evolver** (analiza fallos), **Memory Consolidator** y **Context Compactor**.
- **Sistema de Plugins:** Extiende herramientas con `@anti_tool` en `src/plugins/`.
- **Múltiples Interfaces:** TUI en Go con Bubble Tea (`./anti`), Web Dashboard (`server.py` en `:8000`), modo CLI (`main.py`) y servidor MCP (`src/mcp_server.py`).

---

## Inicio Rápido

### Requisitos
- **Python 3.10+** (`venv` + `pip`)
- **Go 1.22+** (opcional, para compilar la TUI)
- **Docker** (opcional, requerido para ejecutar comandos en sandbox)
- **LM Studio** u **Ollama** (para inferencia local)

### Instalación

```bash
git clone https://github.com/Hunther4/Anti.git
cd Anti

python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Compilar la TUI en Go (opcional)
./install.sh
```

### Configuración (Local-First)

Los archivos `config.local.json` y `config.json` están en `.gitignore` para no exponer llaves:

```bash
cp config.json.example config.local.json
```

Orden de carga al iniciar: `config.local.json` → `config.json`.

### Ejecución

```bash
# TUI en Go
./anti

# Modo CLI directo
python3 main.py

# Web Dashboard (http://localhost:8000)
python3 server.py

# Buscar en memoria Engram
./anti --mem-search "provider bugs"
```

---

## Plugins personalizados

```python
# src/plugins/my_tool.py
from src.plugin_manager import anti_tool

@anti_tool(name="MYTOOL", description="Herramienta personalizada")
def my_tool(raw_args: str) -> str:
    return f"Resultado: {raw_args}"
```

---

## Pruebas

```bash
pytest tests/
```

---

## Licencia

[MIT](LICENSE)
