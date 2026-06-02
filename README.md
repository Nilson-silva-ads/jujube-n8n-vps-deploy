# jujube-n8n-vps-deploy
Deploy do n8n utilizando Docker Compose, PostgreSQL e Cloudflare Tunnel.

# 🚀 Jujube Kids - n8n VPS Deploy

Ambiente conteinerizado para implantação do **n8n core** em ambientes de produção (VPS), utilizando **PostgreSQL** como banco de dados principal e **Cloudflare Tunnel** para exposição segura dos serviços, eliminando a necessidade de abertura de portas públicas no firewall do servidor.

---

## 🛠️ Tecnologias Utilizadas

* **n8n (vias n8nio/n8n:latest):** Plataforma de automação de fluxo de trabalho baseada em nós.
* **PostgreSQL 16:** Banco de dados relacional para armazenamento de dados do n8n.
* **Cloudflare Tunnel (`cloudflared`):** Proxy reverso seguro para conectar o container local à rede da Cloudflare.
* **Docker & Docker Compose:** Gerenciamento e orquestração dos containers.

---

## 🔒 Arquitetura de Segurança

* **Isolamento de Rede:** Todos os serviços rodam dentro de uma rede Docker isolada (`n8n_backend`).
* **Portas Ocultas:** Nenhuma porta do host da VPS é exposta para a internet (`ports:` foi removido do compose). O tráfego externo entra exclusivamente de forma criptografada pelo túnel da Cloudflare.
* **Healthcheck:** O container do n8n só inicia após o PostgreSQL estar 100% pronto e respondendo a conexões.

---

## 🚀 Como Rodar o Projeto

### 1. Pré-requisitos
* Possuir o **Docker** e **Docker Compose** instalados na máquina/VPS.
* Possuir um domínio configurado na Cloudflare.
* Criar um túnel no painel do [Cloudflare Zero Trust](https://one.dash.cloudflare.com/) e obter o `TUNNEL_TOKEN`.

### 2. Configurando o Cloudflare Tunnel
No painel da Cloudflare, adicione um **Public Hostname** apontando para o container:
* **Public Hostname:** `n8n.jujubekids.com.br`
* **Service URL:** `http://n8n:5678`

### 3. Configuração do Ambiente (`.env`)
Crie um arquivo `.env` na raiz do projeto contendo as credenciais (este arquivo está listado no `.gitignore` e não deve ser enviado ao repositório):

```env
# Banco de Dados
POSTGRES_USER=n8n_user
POSTGRES_DB=n8n_database
POSTGRES_PASSWORD=sua_senha_forte

# n8n Configurações
N8N_ENCRYPTION_KEY=chave_aleatoria_longa_aqui
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=seu_usuario
N8N_BASIC_AUTH_PASSWORD=sua_senha

# Cloudflare Token
TUNNEL_TOKEN=seu_token_do_cloudflare_aqui
