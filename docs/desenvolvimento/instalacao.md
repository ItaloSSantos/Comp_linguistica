# Instalação do ambiente de documentação

## Pré-requisitos

- Python 3.10 ou superior.
- Git.

## Passos

```bash
git clone https://github.com/ItaloSSantos/EyeTracking_CorpusAnalysis.git
cd EyeTracking_CorpusAnalysis
python -m venv .venv
```

Ative o ambiente:

```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```

```bash
# Linux/macOS
source .venv/bin/activate
```

Instale as dependências e execute:

```bash
pip install -r requirements-docs.txt
mkdocs serve
```

O portal local ficará normalmente disponível em `http://127.0.0.1:8000`.
