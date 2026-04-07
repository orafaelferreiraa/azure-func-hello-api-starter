# Azure Function - Hello API

API HTTP simples com Azure Functions em Python.

## Pré-requisitos

### 1. Python 3.9+ 

Baixe e instale em: https://www.python.org/downloads/

> **Importante:** Durante a instalação, marque a opção **"Add Python to PATH"**.

Para verificar se está instalado:

```powershell
python --version
```

### 2. Azure Functions Core Tools v4

Instale via npm, Chocolatey ou winget:

```powershell
# via winget (recomendado no Windows)
winget install Microsoft.Azure.FunctionsCoreTools

# ou via npm
npm install -g azure-functions-core-tools@4 --unsafe-perm true

# ou via Chocolatey
choco install azure-functions-core-tools-4
```

Para verificar:

```powershell
func --version
```

- Git (opcional, para clonar o codigo do GitHub).
	- Download: https://git-scm.com/downloads

## Como rodar

1. Instale as dependências Python:

```powershell
python -m pip install -r requirements.txt
```

2. Inicie a function:

```powershell
func start
```

3. Teste no navegador ou terminal:

```
GET  http://localhost:7071/api/hello?name=Rafael
POST http://localhost:7071/api/hello  (body: {"name": "Rafael"})
```

## Estrutura do projeto

```
func/
├── function_app.py        # Código da função HTTP trigger
├── requirements.txt       # Dependências Python
├── host.json              # Configuração do runtime
├── local.settings.json    # Settings locais (não commitar)
└── README.md
```
