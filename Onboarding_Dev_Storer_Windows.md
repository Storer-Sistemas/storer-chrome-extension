# Guia de Onboarding — Ambiente de Desenvolvimento Storer (Windows)

Stack: **NestJS + TypeScript** (backend), **Next.js** (frontend), **PostgreSQL**, **Redis**, **Keycloak**, **Prisma**, **Azure** (Container Apps, Blob, Service Bus) — região `brazilsouth`.

> **Princípio central:** no Windows, todo o desenvolvimento roda **dentro do WSL2 (Ubuntu)**. Node, Docker, repositórios e Claude Code ficam no filesystem do Linux (`~/...`), **nunca** em `/mnt/c/...`. Isso garante performance, file-watcher funcionando e paridade com produção (Linux/Azure).

---

## 1. Base do sistema (lado Windows)

Abra o **PowerShell como Administrador**:

```powershell
# Instala WSL2 + Ubuntu (reinicie o PC ao final)
wsl --install

# Garante WSL2 como padrão
wsl --set-default-version 2
```

Instale as ferramentas de desktop via winget (PowerShell normal):

```powershell
winget install Microsoft.WindowsTerminal
winget install Docker.DockerDesktop
winget install Microsoft.VisualStudioCode
winget install Google.Chrome
winget install Microsoft.Edge
winget install Git.Git
```

No **Docker Desktop** → *Settings → Resources → WSL Integration* → habilite a integração com a distro **Ubuntu**. Mantenha o *Use the WSL 2 based engine* ligado.

> A partir daqui, **todos os comandos rodam dentro do Ubuntu/WSL** (abra o Windows Terminal → aba Ubuntu), salvo indicação contrária.

---

## 2. Preparar o Ubuntu (dentro do WSL)

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential curl wget git unzip ca-certificates gnupg
```

---

## 3. Node e toolchain (dentro do WSL)

Gerenciador de versões **fnm** (respeita o `.nvmrc` de cada repo):

```bash
curl -fsSL https://fnm.vercel.app/install | bash
# reabra o terminal, ou:
source ~/.bashrc

# Node LTS
fnm install --lts
fnm use --lts
fnm default lts-latest

# pnpm via corepack (já vem com o Node)
corepack enable
corepack prepare pnpm@latest --activate

# CLIs globais
npm install -g @nestjs/cli

# Verificação
node --version && npm --version && pnpm --version && nest --version
```

> Em cada repositório, prefira `fnm use` (lê o `.nvmrc`) antes de instalar dependências.

---

## 4. Docker e serviços locais (dentro do WSL)

O Docker já vem do Docker Desktop via integração WSL. Valide:

```bash
docker --version && docker compose version
docker run --rm hello-world
```

Suba os serviços locais com o `docker-compose.dev.yml` (ver Anexo A):

```bash
docker compose -f docker-compose.dev.yml up -d
docker compose -f docker-compose.dev.yml ps
```

Isso levanta **PostgreSQL**, **Redis**, **Keycloak** e **Azurite** (emulador do Blob Storage).

> **Service Bus** não tem emulador confiável — use um namespace de **dev no Azure (brazilsouth)**.

---

## 5. Banco e dados (dentro do WSL)

```bash
# Prisma é usado por projeto; o CLI roda via pnpm/npx
# Dentro do repo:  pnpm prisma migrate dev   |   pnpm prisma studio

# Cliente psql (opcional)
sudo apt install -y postgresql-client
```

Clientes gráficos (instale no **Windows** via winget) que enxergam o `localhost` do WSL:

```powershell
winget install dbeaver.dbeaver
winget install RedisInsight.RedisInsight
```

---

## 6. Azure e DevOps (dentro do WSL)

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

Azure Storage Explorer (GUI, lado Windows, opcional):

```powershell
winget install Microsoft.Azure.StorageExplorer
```

---

## 7. Git e acesso ao Azure Repos (dentro do WSL)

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

## 8. IDE — VS Code

No VS Code, instale a extensão **WSL** e abra os projetos com `code .` de dentro do Ubuntu.

Extensões recomendadas:
- WSL (Remote)
- ESLint, Prettier
- Prisma
- GitLens
- Docker
- GraphQL
- REST Client (ou Thunder Client)

---

## 9. Claude Code (dentro do WSL)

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

## 10. Extensão Chrome (novo projeto de ponto)

- Build via toolchain Node já configurado (Vite/empacotador do projeto).
- Teste: Chrome/Edge → `chrome://extensions` → *Modo do desenvolvedor* → *Carregar sem compactação* apontando para a pasta `dist`.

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

- [ ] WSL2 + Ubuntu instalados; Docker Desktop com integração WSL
- [ ] Repos clonados em `~/...` (não em `/mnt/c/...`)
- [ ] Node LTS via fnm, pnpm via corepack, NestJS CLI
- [ ] `docker compose up` sobe Postgres, Redis, Keycloak e Azurite
- [ ] Azure CLI + extensão azure-devops autenticados
- [ ] SSH configurado no Azure Repos
- [ ] VS Code conectado ao WSL com extensões
- [ ] Claude Code instalado e autenticado
