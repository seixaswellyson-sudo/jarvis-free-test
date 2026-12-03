# Guia de instalação: Jarvis com modelo grátis (Windows)

Este guia leva você do zero até falar com o Jarvis no Chrome. Tudo grátis. Leva uns 30 a 40 minutos na primeira vez.

Importante, sem enrolação:
- O cérebro grátis é mais fraco que o Claude de verdade. Para conversa simples funciona, para coisa pesada você sente a diferença.
- O plano grátis tem limite. Se ele parar de responder com erro "429" ou "rate limit", espere 1 minuto e tente de novo.
- Eu testei tudo isso em Linux. No Windows os comandos são os equivalentes, mas se algo travar, copie a mensagem de erro e mande pro seu assistente.
- NUNCA cole sua chave (senha da API) em chat, e-mail ou GitHub. Cole só na janela preta (terminal), como mostrado abaixo.

## Parte 1: Instalar os programas (uma vez só)

Abra o **PowerShell**: aperte a tecla Windows, digite `PowerShell`, clique em "Abrir".

**Passo 1.** Instale o Node.js (programa que roda o Jarvis). Cole e aperte Enter:

```
winget install OpenJS.NodeJS.LTS
```

**Passo 2.** Instale o Git (programa que baixa o código):

```
winget install Git.Git
```

**Passo 3.** Instale o uv (instala o Python certo sozinho):

```
winget install astral-sh.uv
```

**Passo 4.** FECHE o PowerShell e abra de novo (precisa para os programas novos aparecerem).

**Passo 5.** Confira se deu certo. Cada comando deve mostrar um número de versão (o Node tem que ser 20 ou maior):

```
node -v
git --version
uv --version
```

**Passo 6.** Instale o Claude Code (a "casca" que o Jarvis usa):

```
npm install -g @anthropic-ai/claude-code
```

**Passo 7.** Instale o free-claude-code (faz a casca conversar com modelos grátis):

```
uv tool install --python 3.14 free-claude-code
```

Se aparecer um aviso dizendo que uma pasta "não está no PATH", rode `uv tool update-shell`, feche e abra o PowerShell de novo.

**Passo 8.** Instale o Google Chrome se ainda não tiver. Tem que ser Chrome ou Edge de verdade (janela normal), porque o microfone não funciona dentro do editor de código.

## Parte 2: Baixar o Jarvis

**Passo 9.** Cole:

```
cd $HOME\Desktop
git clone https://github.com/seixaswellyson-sudo/jarvis-free-test.git
cd jarvis-free-test
npm install --onnxruntime-node-install-cuda=skip
```

Vai demorar alguns minutos e mostrar bastante texto. Normal. Pode aparecer "deprecated", ignore.

## Parte 3: Pegar a chave grátis

Escolha UMA das duas.

### Opção A: Gemini (a que você já tem, recomendada para começar)

1. Abra https://aistudio.google.com/apikey no Chrome, logado com sua conta Google.
2. Clique em "Create API key" (ou use a que já existe).
3. Clique em copiar. Deixe copiada, vamos usar no Passo 11.

Nome do modelo que funcionou nos testes: `gemini/gemini-3.5-flash-lite`

### Opção B: NVIDIA NIM (modelo maior, também grátis)

1. Abra https://build.nvidia.com e crie uma conta (pede verificação por celular).
2. Entre em qualquer modelo, clique em "Get API Key" e depois "Generate Key". A chave começa com `nvapi-`.
3. Copie. Nome do modelo padrão do programa: `nvidia_nim/nvidia/nemotron-3-ultra-550b-a55b`

(A opção B eu ainda não testei. Se der erro de modelo, use a A.)

## Parte 4: Ligar o "motor grátis"

Você vai usar DUAS janelas do PowerShell. Deixe as duas abertas.

**Passo 10. Janela 1 (o motor).** Abra um PowerShell novo e cole as linhas abaixo. Na linha da chave, apague `COLE_SUA_CHAVE_AQUI` e cole a chave no lugar, mantendo as aspas:

```
$env:GEMINI_API_KEY = "COLE_SUA_CHAVE_AQUI"
$env:MODEL = "gemini/gemini-3.5-flash-lite"
$env:MODEL_OPUS = $env:MODEL
$env:MODEL_SONNET = $env:MODEL
$env:MODEL_HAIKU = $env:MODEL
$env:MODEL_FABLE = $env:MODEL
fcc-server
```

(Se escolheu a opção B, troque a primeira linha por `$env:NVIDIA_NIM_API_KEY = "nvapi-..."` e o modelo pelo nome da opção B.)

Vai aparecer "running on http://127.0.0.1:8082". **Deixe essa janela aberta.** Fechou, o Jarvis fica mudo.

**Passo 11. Teste rápido do motor.** Abra a Janela 2 (PowerShell novo) e cole:

```
curl.exe http://127.0.0.1:8082/health
```

Tem que aparecer `{"status":"healthy"}`.

## Parte 5: Ligar o Jarvis

**Passo 12. Janela 2.** Cole:

```
cd $HOME\Desktop\jarvis-free-test
$env:ANTHROPIC_BASE_URL = "http://127.0.0.1:8082"
$env:ANTHROPIC_API_KEY = "freecc"
$env:JARVIS_MODEL = "claude-sonnet-5"
npm start
```

(`freecc` é só uma palavra de enfeite, não é chave de verdade.)

Quando aparecer algo como `http://localhost:5173`, deu certo.

**Passo 13. Abrir a interface.** No **Chrome** (janela normal), abra `http://localhost:5173`.

**Passo 14.** Clique em **INITIALISE**. Quando o Chrome perguntar do microfone, clique em **Permitir**.

**Passo 15.** Fale: "Hey Jarvis" e depois sua pergunta. Dica: o microfone começa mudo. Aperte a tecla **Espaço** para falar sem precisar do "Hey Jarvis".

## Como desligar

Em cada janela do PowerShell aperte `Ctrl + C`, depois feche a janela.

## Como ligar de novo outro dia

Repita só o **Passo 10** (Janela 1) e o **Passo 12** (Janela 2). A instalação não precisa refazer.

## Se der problema

| O que aconteceu | O que fazer |
|---|---|
| `winget` não é reconhecido | Atualize o Windows ou instale Node, Git e uv pelos sites oficiais (nodejs.org, git-scm.com, docs.astral.sh/uv) |
| `fcc-server` não é reconhecido | Rode `uv tool update-shell`, feche e abra o PowerShell |
| Erro "429" ou "rate limit" | Limite grátis. Espere 1 minuto. Se repetir muito, troque de modelo ou de chave |
| Jarvis aparece mas não ouve | Está em janela de pré-visualização do editor. Abra no Chrome normal e libere o microfone (cadeado ao lado do endereço) |
| Tela preta/sem imagem | O Chrome precisa de WebGL: atualize o Chrome e ative "aceleração de hardware" nas configurações |
| Erro de modelo "não existe" | Troque o nome do modelo (Passo 10). Para a Gemini, rode https://ai.google.dev/gemini-api/docs/models para ver nomes atuais |
| Notebook com 8 GB lento | Normal ter que fechar outros programas. O modelo roda na nuvem, só a tela roda no seu PC |

## Por padrão o Jarvis não mexe no seu computador

Ele só conversa e pesquisa. Ele só poderia criar arquivos ou rodar comandos se você ligar a variável `JARVIS_ALLOW_WRITES=1`. Deixe desligada até entender bem o que ele faz.

## Conversar com a Instinct (opcional, depois)

O único canal confirmado é e-mail para `mymate@mail.instinct.com`. O Jarvis não tem e-mail pronto, precisa plugar uma ferramenta de e-mail nele. Isso é a próxima etapa, não faz parte deste guia.
