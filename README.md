# SuporteBot

Chatbot de atendimento da ConsertaPro, um software fictício de gestão para assistências técnicas de celulares, computadores e eletrônicos.

O bot cumprimenta o cliente, responde até três perguntas usando apenas a base de conhecimento escrita no prompt, mostra um resumo das respostas e encerra a conversa. É uma adaptação do exemplo "OrderBot" (DeepLearning.AI), usando o Google Gemini como modelo e o Panel como interface web.

## O que você precisa

- Python 3.10 ou mais novo
- Uma chave de API do Gemini, criada gratuitamente em https://aistudio.google.com/apikey

## Como executar no Linux

No terminal, dentro da pasta do projeto:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export GOOGLE_API_KEY="sua-chave-aqui"
panel serve chatbot_assistencia_tecnica.py --show
```

## Como executar no Windows

No PowerShell, dentro da pasta do projeto:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:GOOGLE_API_KEY = "sua-chave-aqui"
panel serve chatbot_assistencia_tecnica.py --show
```

Se o PowerShell bloquear a ativação do ambiente virtual, rode antes `Set-ExecutionPolicy -Scope Process RemoteSigned` e tente de novo.

No Prompt de Comando (cmd), troque a segunda e a quarta linhas por:

```bat
.venv\Scripts\activate.bat
set GOOGLE_API_KEY=sua-chave-aqui
```

## Usando o chatbot

O navegador abre sozinho em http://localhost:5006/chatbot_assistencia_tecnica. O bot já aparece cumprimentando; digite a pergunta e clique em **Enviar**. Depois da terceira pergunta, a conversa é encerrada e o campo de texto é travado. Para começar outra conversa, recarregue a página.

Para parar o servidor, pressione Ctrl+C no terminal.

Nas próximas vezes, basta ativar o ambiente virtual, definir a chave e rodar o `panel serve`; a instalação é feita uma vez só.

## Problemas comuns

| Erro | Causa e solução |
| --- | --- |
| `KeyError: 'GOOGLE_API_KEY'` | A chave não foi definida neste terminal. Rode de novo a linha do `export` (Linux) ou do `$env:` (Windows). |
| `400 API key not valid` | A chave está errada ou incompleta. Copie de novo no AI Studio. |
| `503 UNAVAILABLE` | O modelo está sobrecarregado no Google. Espere alguns minutos ou use outro modelo (veja abaixo). |
| `404 NOT_FOUND` | O modelo não está disponível para a sua chave. Use outro modelo (veja abaixo). |

## Trocando o modelo

O modelo padrão é o `gemini-3.5-flash`. Para usar outro, defina a variável `GEMINI_MODEL` antes de rodar o `panel serve`:

```bash
export GEMINI_MODEL="gemini-3.5-flash-lite"      # Linux
```

```powershell
$env:GEMINI_MODEL = "gemini-3.5-flash-lite"      # Windows (PowerShell)
```

## Cuidado com a chave

A chave de API é pessoal. Não a escreva dentro do código nem a envie para o GitHub.
