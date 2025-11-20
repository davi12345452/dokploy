# 🖥️ Deploy Dokploy na GCP - Passo a Passo pelo Console Web

## Guia completo para buildar o Dokploy do zero usando apenas o console da GCP

---

## 📋 PARTE 1: Criar a VM

### Passo 1: Acessar Google Cloud Console
1. Abra: **https://console.cloud.google.com**
2. Faça login com sua conta Google
3. Selecione ou crie um projeto

### Passo 2: Ir para Compute Engine
1. No menu lateral (☰), clique em **"Compute Engine"**
2. Clique em **"Instâncias de VM"**
3. Clique no botão **"CRIAR INSTÂNCIA"**

### Passo 3: Configurar a VM

**Nome e Região:**
```
Nome: dokploy-server
Região: us-central1 (Iowa) - para free tier
Zona: us-central1-a (qualquer)
```

**Configuração da Máquina:**
```
Série: E2
Tipo de máquina: e2-small (2 vCPU, 2 GB de memória)

  OU para free tier:
  e2-micro (2 vCPU compartilhadas, 1 GB)
  ⚠️ Aviso: "Esta máquina está qualificada para o nível gratuito do Compute Engine"
```

**Disco de Inicialização:**
1. Clique em **"ALTERAR"**
2. Configure:
   ```
   Sistema operacional: Ubuntu
   Versão: Ubuntu 24.04 LTS x86/64
   Tipo de disco de inicialização: SSD persistente balanceado
   Tamanho (GB): 30
   ```
3. Clique em **"SELECIONAR"**

**Firewall:**
1. Role para baixo até "Firewall"
2. Marque as opções:
   ```
   ✅ Permitir tráfego HTTP
   ✅ Permitir tráfego HTTPS
   ```

**Rede (Expandir configurações avançadas):**
1. Clique em **"Rede, discos, segurança, gerenciamento, locatário exclusivo"**
2. Vá na aba **"Rede"**
3. Em "Marcações de rede", adicione:
   ```
   http-server
   https-server
   ```

### Passo 4: Criar a VM
1. Clique no botão azul **"CRIAR"** no final da página
2. Aguarde 1-2 minutos até a VM ficar pronta
3. Quando aparecer um ✅ verde, está pronta!

---

## 🔥 PARTE 2: Configurar Firewall para Porta 3000

### Passo 5: Criar Regra de Firewall

1. No menu lateral (☰), vá em **"VPC Network"** → **"Firewall"**
2. Clique em **"CRIAR REGRA DE FIREWALL"**

**Configure a regra:**
```
Nome: allow-dokploy-port-3000

Descrição: Allow Dokploy web interface on port 3000

Registros: Desativado

Rede: default

Prioridade: 1000

Direção do tráfego: Entrada (Ingress)

Ação na correspondência: Permitir

Destinos: Tags de destino especificadas

Tags de destino: http-server

Filtro de origem: Intervalos de IPv4

Intervalos de IPv4 de origem: 0.0.0.0/0

Filtro de origem secundário: Nenhum

Protocolos e portas:
  ✅ Especificados
  ✅ TCP
  Portas: 3000
```

3. Clique em **"CRIAR"**

---

## 💻 PARTE 3: Conectar na VM via SSH

### Passo 6: Abrir SSH

1. Volte em **"Compute Engine"** → **"Instâncias de VM"**
2. Encontre sua VM **"dokploy-server"**
3. Na coluna **"Conectar"**, clique no botão **"SSH"**
4. Uma nova janela/aba vai abrir com o terminal SSH
5. Aguarde alguns segundos para conectar

✅ Quando aparecer algo tipo:
```
seu-usuario@dokploy-server:~$
```
Significa que está conectado!

---

## 🐳 PARTE 4: Instalar Docker

### Passo 7: Atualizar Sistema

No terminal SSH, cole esses comandos:

```bash
# Atualizar lista de pacotes
sudo apt update

# Upgrade de pacotes (pressione Enter quando pedir confirmação)
sudo apt upgrade -y
```

Aguarde 2-3 minutos.

### Passo 8: Instalar Docker

```bash
# Baixar script de instalação do Docker
curl -fsSL https://get.docker.com -o get-docker.sh

# Executar instalação
sudo sh get-docker.sh

# Adicionar seu usuário ao grupo docker (para não precisar de sudo)
sudo usermod -aG docker $USER

# Ativar mudanças de grupo
newgrp docker

# Verificar se Docker está rodando
docker --version
```

Você deve ver algo como:
```
Docker version 27.x.x, build xxxxx
```

---

## 📦 PARTE 5: Instalar Dependências

### Passo 9: Instalar Node.js 20

```bash
# Instalar curl e outras dependências
sudo apt install -y curl git

# Baixar e instalar Node.js 20 via NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Verificar instalação
node --version
npm --version
```

Deve mostrar Node v20.x.x

### Passo 10: Instalar pnpm

```bash
# Instalar pnpm globalmente
npm install -g pnpm

# Verificar instalação
pnpm --version
```

Deve mostrar pnpm 9.x.x ou similar

---

## 🎯 PARTE 6: Clonar e Buildar Dokploy

### Passo 11: Clonar Repositório Oficial

```bash
# Ir para home
cd ~

# Clonar repositório oficial do Dokploy
git clone https://github.com/Dokploy/dokploy.git

# Entrar na pasta
cd dokploy

# Ver qual branch/versão
git log --oneline -1
```

### Passo 12: Instalar Dependências do Projeto

```bash
# Instalar todas as dependências (vai demorar 3-5 minutos)
pnpm install --frozen-lockfile
```

⏳ **Aguarde... pode levar alguns minutos dependendo da VM**

---

## 🏗️ PARTE 7: Configurar Ambiente

### Passo 13: Criar Arquivo .env

```bash
# Ir para a pasta da aplicação principal
cd ~/dokploy/apps/dokploy

# Copiar arquivo de exemplo
cp .env.production.example .env

# Editar arquivo .env
nano .env
```

**No nano, ajuste as seguintes variáveis:**

```bash
# URL do banco PostgreSQL (vamos criar via Docker depois)
DATABASE_URL="postgres://dokploy:dokploy123@localhost:5432/dokploy"

# Porta da aplicação
PORT=3000

# Ambiente
NODE_ENV=production

# Host Redis (vamos criar via Docker depois)
REDIS_HOST=localhost
```

**Para salvar no nano:**
1. Pressione `Ctrl + O` (salvar)
2. Pressione `Enter` (confirmar nome)
3. Pressione `Ctrl + X` (sair)

---

## 🗄️ PARTE 8: Subir PostgreSQL e Redis (via Docker)

### Passo 14: Criar PostgreSQL

```bash
# Criar volume para persistência
docker volume create dokploy-postgres-data

# Criar container PostgreSQL
docker run -d \
  --name dokploy-postgres \
  --restart unless-stopped \
  -e POSTGRES_USER=dokploy \
  -e POSTGRES_PASSWORD=dokploy123 \
  -e POSTGRES_DB=dokploy \
  -v dokploy-postgres-data:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:16

# Verificar se está rodando
docker ps | grep postgres
```

### Passo 15: Criar Redis

```bash
# Criar volume para Redis
docker volume create dokploy-redis-data

# Criar container Redis
docker run -d \
  --name dokploy-redis \
  --restart unless-stopped \
  -v dokploy-redis-data:/data \
  -p 6379:6379 \
  redis:7

# Verificar se está rodando
docker ps | grep redis
```

**Verificar ambos os containers:**
```bash
docker ps
```

Deve mostrar 2 containers rodando: `dokploy-postgres` e `dokploy-redis`

---

## 🔨 PARTE 9: Buildar o Dokploy

### Passo 16: Setup Inicial

```bash
# Voltar para raiz do projeto
cd ~/dokploy

# Rodar setup (cria estruturas, migrations, etc)
pnpm run dokploy:setup
```

⏳ Aguarde alguns minutos. Deve rodar migrations do banco.

### Passo 17: Build da Aplicação

```bash
# Build completo (server + Next.js)
pnpm run dokploy:build
```

⏳ **Isso VAI DEMORAR! 10-20 minutos dependendo da VM**

Você vai ver:
- Building server...
- Building Next.js...
- Compilando TypeScript...
- Minificando assets...

☕ **Pegue um café, vai demorar!**

---

## 🚀 PARTE 10: Iniciar o Dokploy

### Passo 18: Rodar em Modo de Produção

```bash
# Iniciar aplicação
pnpm run dokploy:start
```

Você deve ver logs como:
```
Server started on port 3000
Database connected
Redis connected
Deployment worker initialized
```

**⚠️ IMPORTANTE:** O terminal vai ficar "travado" mostrando logs. Isso é normal!

---

## 🌐 PARTE 11: Acessar o Dokploy

### Passo 19: Obter IP da VM

**Opção 1: Pelo Console**
1. Vá em **Compute Engine** → **Instâncias de VM**
2. Veja a coluna **"IP externo"**
3. Copie o IP (ex: `35.123.456.789`)

**Opção 2: Pelo terminal (abra outro SSH)**
```bash
curl ifconfig.me
```

### Passo 20: Acessar no Navegador

Abra seu navegador e acesse:
```
http://SEU_IP_AQUI:3000
```

Exemplo:
```
http://35.123.456.789:3000
```

---

## 🎉 PARTE 12: Configuração Inicial

### Passo 21: Criar Usuário Admin

Na primeira vez que acessar, você vai ver:

1. **Tela de Setup Inicial**
2. Preencha:
   ```
   Email: seu@email.com
   Senha: [senha forte de 12+ caracteres]
   Confirmar senha: [mesma senha]
   ```
3. Clique em **"Create Admin Account"**

### Passo 22: Login

1. Faça login com as credenciais que criou
2. Pronto! Você está dentro do Dokploy! 🎉

---

## 🔧 PARTE 13: Rodar em Background (Opcional)

Se você fechou o terminal e a aplicação parou, vamos rodar em background.

### Passo 23: Usar PM2 ou Screen

**Opção 1: Instalar PM2**
```bash
# Instalar PM2
npm install -g pm2

# Ir para pasta do Dokploy
cd ~/dokploy

# Rodar com PM2
pm2 start --name dokploy "pnpm run dokploy:start"

# Salvar para reiniciar automaticamente
pm2 save

# Configurar PM2 para iniciar com o sistema
pm2 startup
# (copie e execute o comando que aparecer)

# Ver logs
pm2 logs dokploy

# Ver status
pm2 status
```

**Opção 2: Usar Screen (mais simples)**
```bash
# Instalar screen
sudo apt install screen -y

# Criar sessão
screen -S dokploy

# Ir para pasta e rodar
cd ~/dokploy
pnpm run dokploy:start

# Desconectar da sessão (deixa rodando)
# Pressione: Ctrl + A, depois D

# Para voltar à sessão depois
screen -r dokploy
```

---

## ✅ Verificar Se Tudo Está Funcionando

### Checklist Final:

```bash
# 1. Docker rodando?
docker ps
# Deve mostrar: dokploy-postgres e dokploy-redis

# 2. PostgreSQL acessível?
docker exec -it dokploy-postgres psql -U dokploy -c "\l"
# Deve listar o banco "dokploy"

# 3. Redis acessível?
docker exec -it dokploy-redis redis-cli ping
# Deve retornar: PONG

# 4. Aplicação rodando?
curl localhost:3000
# Deve retornar HTML da página

# 5. Acessível externamente?
# No seu computador, acesse: http://IP_DA_VM:3000
```

---

## 🐛 Troubleshooting

### Problema: "Cannot connect to database"

```bash
# Verificar se PostgreSQL está rodando
docker ps | grep postgres

# Ver logs do PostgreSQL
docker logs dokploy-postgres

# Testar conexão manual
docker exec -it dokploy-postgres psql -U dokploy -d dokploy
```

### Problema: "Redis connection failed"

```bash
# Verificar se Redis está rodando
docker ps | grep redis

# Ver logs
docker logs dokploy-redis

# Testar conexão
docker exec -it dokploy-redis redis-cli ping
```

### Problema: Build falhou

```bash
# Limpar node_modules e tentar novamente
cd ~/dokploy
rm -rf node_modules
rm -rf apps/*/node_modules
rm -rf packages/*/node_modules
pnpm install --frozen-lockfile
pnpm run dokploy:build
```

### Problema: Sem memória (VM e2-micro)

Se a VM trava durante o build:

**Criar arquivo de swap:**
```bash
# Criar swap de 2GB
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Tornar permanente
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Verificar
free -h
```

Tente o build novamente.

### Problema: Porta 3000 não acessível

```bash
# Verificar se firewall da GCP está configurado
# Vá no console → VPC Network → Firewall
# Deve ter regra "allow-dokploy-port-3000"

# Verificar se aplicação está escutando na porta
sudo netstat -tulpn | grep 3000
```

---

## 📊 Monitorar Recursos

```bash
# Ver uso de CPU e RAM em tempo real
htop

# Se não tiver htop instalado:
sudo apt install htop -y

# Ver uso de disco
df -h

# Ver uso dos containers
docker stats
```

---

## 🛑 Parar/Reiniciar Dokploy

```bash
# Se rodando com PM2
pm2 stop dokploy
pm2 start dokploy
pm2 restart dokploy

# Se rodando com screen
screen -r dokploy
# Pressione Ctrl+C para parar
# Rode: pnpm run dokploy:start
# Ctrl+A depois D para desconectar

# Parar containers Docker
docker stop dokploy-postgres dokploy-redis

# Iniciar containers Docker
docker start dokploy-postgres dokploy-redis
```

---

## 💰 Estimativa de Tempo

| Etapa | Tempo Estimado |
|-------|----------------|
| Criar VM | 2-3 min |
| Configurar Firewall | 1-2 min |
| Instalar Docker | 3-5 min |
| Instalar Node/pnpm | 2-3 min |
| Clonar repositório | 1 min |
| pnpm install | 5-10 min |
| Setup inicial | 2-3 min |
| Build completo | 10-20 min |
| **TOTAL** | **~30-45 min** |

**VM e2-micro:** Pode levar até 1 hora no build
**VM e2-small:** ~30-40 minutos total

---

## 🎯 Próximos Passos

Agora que o Dokploy está rodando:

1. **Explorar a Interface**
   - Dashboard
   - Projects
   - Applications
   - Settings

2. **Fazer Primeiro Deploy**
   - Conectar repositório Git
   - Deploy automático
   - Ver logs em tempo real

3. **Configurar Domínio (Opcional)**
   - Comprar domínio
   - Apontar para IP da VM
   - SSL automático (Let's Encrypt)

4. **Configurar Backups**
   - Backup automático do PostgreSQL
   - Snapshot da VM

---

## 📚 Referências

- Dokploy Docs: https://docs.dokploy.com
- GitHub Oficial: https://github.com/Dokploy/dokploy
- GCP Docs: https://cloud.google.com/compute/docs
- Docker Docs: https://docs.docker.com

---

## 🆘 Precisa de Ajuda?

- Discord Dokploy: https://discord.gg/2tBnJ3jDJc
- GitHub Issues: https://github.com/Dokploy/dokploy/issues
- Documentação: https://docs.dokploy.com

---

**Feito com ☕ para você testar o Dokploy e entender como ele funciona!**
