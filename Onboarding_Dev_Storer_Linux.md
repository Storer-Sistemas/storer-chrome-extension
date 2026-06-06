# Guia de Onboarding — Ambiente de Desenvolvimento Storer (Linux)

Stack: **NestJS + TypeScript** (backend), **Next.js** (frontend), **PostgreSQL**, **Redis**, **Keycloak**, **Prisma**, **Azure** (Container Apps, Blob, Service Bus) — região `brazilsouth`.

> Guia para máquina **Linux nativa** (Ubuntu/Debian). Mantenha repositórios e `node_modules` no seu home (`~/...`). Em produção o ambiente é Linux, então aqui já há paridade natural.

---

## 1. Base do sistema

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential curl wget git unzip ca-certificates gnupg lsb-release
```

> Em distros não-Debian (Fedora/Arch), troque `apt` pelo gerenciador equivalente (`dnf`/`pacman`).

---

## 2. Node e toolchain

Gerenciador de versões **fnm** (respeita o `.nvmrc` de cada repo):

```bash
curl -fsSL https://fnm.vercel.app/install | bash
source ~/.bashrc   # ou ~/.zshrc

# Node LTS
fnm install --lts
fnm use --lts
fnm default lts-latest

# pnpm via corepack
corepack enable
corepack prepare pnpm@latest --activate

# CLIs globais
npm install -g @nestjs/cli

# Verificação
node --version && npm --version && pnpm --version && nest --version
```

> Em cada repositório, rode `fnm use` (lê o `.nvmrc`) antes de instalar dependências.

---

## 3. Docker Engine e serviços locais

Instale o **Docker Engine** (script oficial) e habilite uso sem sudo:

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker   # ou faça logout/login

# Verificação
docker --version && docker compose version
docker run --rm hello-world
```

Suba os serviços locais com o `docker-compose.dev.yml` (ver Anexo A):

```bash
docker compose -f docker-compose.dev.yml up -d
docker compose -f docker-compose.dev.yml ps
```

Levanta **PostgreSQL**, **Redis**, **Keycloak** e **Azurite** (emulador do Blob Storage).

> **Service Bus** não tem emulador confiável — use um namespace de **dev no Azure (brazilsouth)**.

---

## 4. Banco e dados

```bash
# Prisma roda por projeto via pnpm/npx:
#   pnpm prisma migrate dev   |   pnpm prisma studio

# Cliente psql (opcional)
sudo apt install -y postgresql-client
```

Clientes gráficos (opcionais):

```bash
# DBeaver via snap
sudo snap install dbeaver-ce

# RedisInsight: baixe o .deb/AppImage em redis.io/insight
```

---

## 5. Azure e DevOps

```bash
# Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
az extension add --name azure-devops

# azcopy
wget -O azcopy.tar.gz https://aka.ms/downloadazcopy-v10-linux
tar -xf azcopy.tar.gz && sudo cp ./azcopy_linux_amd64_*/azcopy /usr/local/bin/ && rm -rf azcopy*

# Login
az login
az account set --subscription "<SUA_SUBSCRIPTION>"
az devops configure --defaults organization=https://dev.azure.com/storer-sistemas
```

> Em ambiente headless (sem navegador), use `az login --use-device-code`.

---

## 6. Git e acesso ao Azure Repos

```bash
git config --global user.name "Seu Nome"
git config --global user.email "voce@storer.com.br"
git config --global init.defaultBranch main
git config --global pull.rebase true

# Chave SSH para o Azure DevOps
ssh-keygen -t ed25519 -C "voce@storer.com.br"
cat ~/.ssh/id_ed25519.pub   # adicione em: Azure DevOps → User settings → SSH public keys
```

---

## 7. IDE — VS Code

```bash
# Instalação via repo oficial Microsoft
sudo snap install code --classic
```

Extensões recomendadas:
- ESLint, Prettier
- Prisma
- GitLens
- Docker
- GraphQL
- REST Client (ou Thunder Client)

---

## 8. Claude Code

Instalador nativo (recomendado, dispensa Node):

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Alternativa via npm (requer Node 18+; **não** usar `sudo`):

```bash
npm install -g @anthropic-ai/claude-code
```

Verifique e autentique:

```bash
claude --version
claude        # primeira execução pede login/API key
```

---

## 9. Extensão Chrome (novo projeto de ponto)

- Build via toolchain Node já configurado (Vite/empacotador do projeto).
- Teste: Chrome/Edge → `chrome://extensions` → *Modo do desenvolvedor* → *Carregar sem compactação* apontando para a pasta `dist`.

```bash
# Chrome (Ubuntu)
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb && rm google-chrome-stable_current_amd64.deb
```

---

## Anexo A — `docker-compose.dev.yml` (serviços locais)

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: storer
      POSTGRES_PASSWORD: storer
      POSTGRES_DB: storer_dev
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  keycloak:
    image: quay.io/keycloak/keycloak:latest
    command: ["start-dev"]
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: admin
    ports: ["8080:8080"]

  azurite:
    image: mcr.microsoft.com/azure-storage/azurite
    command: "azurite --blobHost 0.0.0.0"
    ports: ["10000:10000", "10001:10001", "10002:10002"]
    volumes: ["azurite:/data"]

volumes:
  pgdata:
  azurite:
```

---

## Checklist final

- [ ] Pacotes base instalados (build-essential, git, curl)
- [ ] Node LTS via fnm, pnpm via corepack, NestJS CLI
- [ ] Docker Engine sem sudo; `docker compose up` sobe Postgres, Redis, Keycloak e Azurite
- [ ] Azure CLI + extensão azure-devops autenticados
- [ ] SSH configurado no Azure Repos
- [ ] VS Code com extensões
- [ ] Claude Code instalado e autenticado
