# 🤖 ErickBot - Chatbot com IA para Análise de Documentos

Meu primeiro chatbot desenvolvido com Python e IA. O ErickBot é um assistente virtual que consegue "ler" diferentes fontes de conteúdo (sites, PDFs e vídeos do YouTube) e responder perguntas com base no que foi carregado.

## 🎯 Objetivo

Este projeto representa meu primeiro contato com automações e IA. Estou estudando para aplicar esses conceitos na minha área principal: **Análise de Dados** – automatizando relatórios, extraindo insights de documentos não estruturados e resumindo fontes multimídia.

## 🧠 Stack Tecnológica

| Ferramenta | Finalidade |
|------------|------------|
| Python 3.10+ | Linguagem principal |
| LangChain | Orquestração da IA |
| ChatGroq | Conexão com o modelo Llama |
| Llama 3.3-70b | Modelo de linguagem |
| WebBaseLoader | Leitura de sites |
| PyPDFLoader | Leitura de PDFs |
| YoutubeLoader | Transcrição de vídeos |

## ⚙️ Funcionalidades (fase de teste)

- ✅ Carregar conteúdo de um **site** via URL
- ✅ Carregar conteúdo de um **PDF** (caminho fixo no código)
- ✅ Carregar transcrição de um **vídeo do YouTube**
- ✅ Manter contexto da conversa enquanto o programa estiver rodando
- ✅ Responder perguntas baseadas EXCLUSIVAMENTE no documento carregado

## 🚧 Limitações atuais

- Apenas um documento por sessão
- Sem persistência de memória entre sessões
- PDF com caminho fixo (não dinâmico por input)
- Sem tratamento robusto de erros

## 📦 Como rodar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/SEU_USUARIO/ErickBot.git
cd ErickBot
