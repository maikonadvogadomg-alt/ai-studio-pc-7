# 📋 Plano do projeto: ai-studio-pc (7)

_Gerado em 04/12/2026, 08:50:13 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 89 |
| Linhas | 10.191 |
| Telas/páginas | 12 |
| Rotas do backend | 0 |
| Chamadas do app | 0 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 6 |

**Linguagens:** Imagem (30), JavaScript (25), HTML (12), Imagem SVG (5), JSON (4), Python (4), Ícone (2), Markdown (2), YAML (1), CSS (1), Batch (Windows) (1), Shell (1), Outros (1)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 5 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 🔐 Criar um .env.example com: DADOS_EM, LOCALAPPDATA, PONTE_BASE, PONTE_CODIGO, PONTE_PORTA, TESTE_SAIR (os valores você coloca no servidor, nunca no código)
3. 📝 Criar um README.md explicando como rodar
4. 🚫 Criar .gitignore (não mandar node_modules ao GitHub)

## 🚀 Por onde começa
- `app/ferramentas/navegador-sk/index.html`
- `app/index.html`
- `index.html`

## ⌨️ Comandos (package.json)
| Pasta | Comando | O que roda |
|---|---|---|
| . | `npm run programa` | `electron .` |
| . | `npm run exe` | `electron-builder --win nsis portable --x64 --publish never` |

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `app/ferramentas/banco-neon.html` | app/ferramentas/banco-neon.html |
| `app/ferramentas/chat-rapido.html` | app/ferramentas/chat-rapido.html |
| `app/ferramentas/desmontador-backup.html` | app/ferramentas/desmontador-backup.html |
| `app/ferramentas/dividir-juntar.html` | app/ferramentas/dividir-juntar.html |
| `app/ferramentas/gerenciador-chaves.html` | app/ferramentas/gerenciador-chaves.html |
| `app/ferramentas/imagem.html` | app/ferramentas/imagem.html |
| `app/ferramentas/leitor-backup.html` | app/ferramentas/leitor-backup.html |
| `app/ferramentas/markdown.html` | app/ferramentas/markdown.html |
| `app/ferramentas/navegador-sk/index.html` | app/ferramentas/navegador-sk/index.html |
| `app/index.html` | app/index.html |
| `electron/navegador.html` | electron/navegador.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
_Nenhum encontrado._

## 📡 O que o app pede ao servidor
_Nenhum encontrado._

## 🔌 O que falta no backend
✅ Tudo que o app chama tem rota no projeto (ou o app não usa servidor).

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
- `DADOS_EM`
- `LOCALAPPDATA`
- `PONTE_BASE`
- `PONTE_CODIGO`
- `PONTE_PORTA`
- `TESTE_SAIR`

_Só os nomes. Os valores (chaves, senhas) nunca vão no código nem no GitHub._

## 🌐 Serviços de fora que ele acessa
- api.allorigins.win
- api.codetabs.com
- cdn.jsdelivr.net
- corsproxy.io
- github.com
- html.duckduckgo.com
- portal.stf.jus.br
- portal.trt3.jus.br
- pt.wikipedia.org
- r.jina.ai
- raw.github.com
- stuartk.com
- stuk.github.io
- translate.googleapis.com
- www.gov.br
- www.jusbrasil.com.br
- www.planalto.gov.br
- www.stj.jus.br
- www.tjmg.jus.br

## 📦 Peças principais (dependências)
`msedge-tts` · `ws`

## 🧹 Arquivos com coisa da Replit
- app/js/lib/guia-maikon.js
- app/kits/organizar.py
- app/kits/servir.py
- app/service-worker.js
- service-worker.js

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Não tem backend: o site sozinho basta (Netlify ou GitHub Pages).
3. Variáveis: cadastrar 6 variável(is) no servidor (lista acima).
4. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
5. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 .github/
│  └─ 📁 workflows/
│     └─ programa-exe.yml
├─ 📁 app/
│  ├─ 📁 ferramentas/
│  │  ├─ 📁 navegador-sk/
│  │  │  ├─ 📁 css/
│  │  │  │  └─ estilo.css
│  │  │  ├─ 📁 icones/
│  │  │  │  └─ icone.svg
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ 00-base.js
│  │  │  │  ├─ 10-busca.js
│  │  │  │  ├─ 20-traducao.js
│  │  │  │  ├─ 30-leitura.js
│  │  │  │  ├─ 40-pagina.js
│  │  │  │  ├─ 50-guardar.js
│  │  │  │  └─ 90-inicio.js
│  │  │  ├─ index.html
│  │  │  ├─ LEIA-ME.md
│  │  │  ├─ manifest.json
│  │  │  └─ sw.js
│  │  ├─ banco-neon.html
│  │  ├─ chat-rapido.html
│  │  ├─ desmontador-backup.html
│  │  ├─ dividir-juntar.html
│  │  ├─ gerenciador-chaves.html
│  │  ├─ imagem.html
│  │  ├─ leitor-backup.html
│  │  └─ markdown.html
│  ├─ 📁 icons/
│  │  ├─ apple-touch-icon.png
│  │  ├─ icon-128.png
│  │  ├─ icon-144.png
│  │  ├─ icon-152.png
│  │  ├─ icon-16.png
│  │  ├─ icon-180.png
│  │  ├─ icon-192.png
│  │  ├─ icon-32.png
│  │  ├─ icon-384.png
│  │  ├─ icon-48.png
│  │  ├─ icon-512.png
│  │  ├─ icon-72.png
│  │  ├─ icon-96.png
│  │  ├─ icon.svg
│  │  ├─ maskable-192.png
│  │  ├─ maskable-512.png
│  │  └─ maskable.svg
│  ├─ 📁 js/
│  │  ├─ 📁 lib/
│  │  │  └─ guia-maikon.js
│  │  ├─ pc-acoes.js
│  │  ├─ pc-extras.js
│  │  ├─ ponte-pai.js
│  │  ├─ regras-resumo.js
│  │  └─ zip-indice.js
│  ├─ 📁 kits/
│  │  ├─ juntar.py
│  │  ├─ organizar.py
│  │  ├─ servir.py
│  │  ├─ verificar.bat
│  │  ├─ verificar.sh
│  │  └─ voz-francisco.py
│  ├─ 📁 lib/
│  │  ├─ jszip.min.js
│  │  └─ segredos.js
│  ├─ favicon.ico
│  ├─ index.html
│  ├─ manifest.json
│  └─ service-worker.js
├─ 📁 electron/
│  ├─ instalar.nsh
│  ├─ main.cjs
│  ├─ navegador.html
│  ├─ ponte.cjs
│  ├─ preload-nav.cjs
│  ├─ preload.cjs
│  ├─ saude.cjs
│  ├─ terminal.cjs
│  └─ voz.cjs
├─ 📁 icons/
│  ├─ apple-touch-icon.png
│  ├─ icon-128.png
│  ├─ icon-144.png
│  ├─ icon-152.png
│  ├─ icon-16.png
│  ├─ icon-180.png
│  ├─ icon-192.png
│  ├─ icon-32.png
│  ├─ icon-384.png
│  ├─ icon-48.png
│  ├─ icon-512.png
│  ├─ icon-72.png
│  ├─ icon-96.png
│  ├─ icon.svg
│  ├─ maskable-192.png
│  ├─ maskable-512.png
│  └─ maskable.svg
├─ favicon.ico
├─ index.html
├─ LEIA-ME.md
├─ manifest.json
├─ package.json
└─ service-worker.js
```
