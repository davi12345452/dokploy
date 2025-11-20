# 🔧 Dokploy GCP - Continuação e Troubleshooting

## A partir de onde você parou (erros de build)

Você está aqui:
```
✅ Docker instalado
✅ Node.js 20 instalado
✅ pnpm instalado
✅ Repositório clonado
✅ PostgreSQL container rodando
✅ Redis container rodando
❌ pnpm install falhou (falta make/build-tools)
❌ tsx não encontrado
```

---

## 🛠️ SOLUÇÃO: Instalar Build Tools

### Passo 1: Instalar ferramentas de compilação

```bash
# Instalar build-essential (make, g++, gcc)
sudo apt install -y build-essential python3 python3-pip pkg-config libsecret-1-dev
```

**O que isso instala:**
- `build-essential`: make, gcc, g++ (compiladores C/C++)
- `python3`: Necessário para node-gyp
- `pkg-config`: Gerenciador de bibliotecas
- `libsecret-1-dev`: Biblioteca para node-pty

### Passo 2: Limpar instalação anterior e reinstalar

```bash
# Ir para pasta do Dokploy
cd ~/dokploy

# Limpar node_modules e caches
rm -rf node_modules
rm -rf apps/*/node_modules
rm -rf packages/*/node_modules
rm -rf ~/.pnpm-store

# Reinstalar tudo com as build tools agora disponíveis
pnpm install --frozen-lockfile
```

⏳ **Aguarde 5-10 minutos** - agora deve compilar `node-pty` com sucesso!

**Você deve ver no final:**
```
✓ Packages: +1401
✓ Done in XXXs
```

---

## 🚀 PARTE 1: Setup Inicial

### Passo 3: Verificar arquivo .env

```bash
# Ir para pasta da aplicação
cd ~/dokploy/apps/dokploy

# Verificar se .env existe
cat .env
```

**Deve mostrar algo assim:**
```env
DATABASE_URL="postgres://dokploy:dokploy123@localhost:5432/dokploy"
PORT=3000
NODE_ENV=production
```

**Se o arquivo .env NÃO existir ou estiver errado, recrie:**

```bash
# Criar arquivo .env do zero
cat > .env << 'EOF'
DATABASE_URL="postgres://dokploy:dokploy123@localhost:5432/dokploy"
PORT=3000
NODE_ENV=production
REDIS_HOST=localhost
EOF
```

### Passo 4: Rodar Setup (Migrations)

```bash
# Voltar para raiz do projeto
cd ~/dokploy

# Rodar setup (cria estruturas e roda migrations)
pnpm run dokploy:setup
```

**Você deve ver:**
```
Setting up directories...
Setting up default middlewares...
Running migrations...
✓ Migrations completed
```

⏳ **Aguarde 1-2 minutos**

---

## 🏗️ PARTE 2: Build da Aplicação

### Passo 5: Build do Server

```bash
# Build apenas do servidor (mais rápido para testar)
cd ~/dokploy
pnpm run server:build
```

Ou fazer build completo:

```bash
# Build completo (server + Next.js)
pnpm run dokploy:build
```

⏳ **ATENÇÃO: Isso VAI DEMORAR!**
- **e2-small**: 10-15 minutos
- **e2-micro**: 20-30 minutos (pode precisar de swap!)

**Se a VM travar ou ficar sem memória, vá para o Passo 6 antes de buildar!**

---

## 💾 PARTE 3: Criar SWAP (se VM e2-micro ou está travando)

### Passo 6: Adicionar Swap de 2GB (OPCIONAL mas recomendado)

```bash
# Verificar memória disponível
free -h

# Criar arquivo de swap de 2GB
sudo fallocate -l 2G /swapfile

# Definir permissões corretas
sudo chmod 600 /swapfile

# Formatar como swap
sudo mkswap /swapfile

# Ativar swap
sudo swapon /swapfile

# Verificar se swap está ativo
free -h
# Deve mostrar swap com 2.0Gi

# Tornar permanente (sobrevive a reboot)
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Ajustar swappiness (usar swap menos agressivamente)
sudo sysctl vm.swappiness=10
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
```

**Agora tente o build novamente:**

```bash
cd ~/dokploy
pnpm run dokploy:build
```

---

## 🚀 PARTE 4: Iniciar o Dokploy

### Passo 7: Modo de Desenvolvimento (mais rápido para testar)

```bash
cd ~/dokploy

# Rodar em modo dev (não precisa de build, hot reload)
pnpm run dokploy:dev
```

**OU**

### Passo 8: Modo de Produção (depois do build)

```bash
cd ~/dokploy

# Rodar em produção
pnpm run dokploy:start
```

**Você deve ver:**
```
Server running on port 3000
Database connected
Redis connected
```

---

## 🌐 PARTE 5: Acessar o Dokploy

### Passo 9: Obter IP da VM

**No terminal SSH:**
```bash
curl ifconfig.me
```

Ou veja no **Console GCP** → **Compute Engine** → coluna "IP externo"

### Passo 10: Acessar no Navegador

```
http://SEU_IP:3000
```

Exemplo:
```
http://34.123.45.67:3000
```

---

## 🔄 PARTE 6: Rodar em Background

O terminal vai ficar "travado" mostrando logs. Para rodar em background:

### Opção 1: PM2 (Recomendado)

```bash
# Instalar PM2 globalmente
sudo npm install -g pm2

# Ir para pasta do projeto
cd ~/dokploy

# Iniciar com PM2
pm2 start --name dokploy "pnpm run dokploy:start"

# Ver status
pm2 status

# Ver logs em tempo real
pm2 logs dokploy

# Parar
pm2 stop dokploy

# Reiniciar
pm2 restart dokploy

# Configurar para iniciar automaticamente no boot
pm2 startup
# (copie e execute o comando que aparecer)
pm2 save
```

### Opção 2: Screen (Mais simples)

```bash
# Instalar screen
sudo apt install screen -y

# Criar sessão do screen
screen -S dokploy

# Agora dentro do screen, rode:
cd ~/dokploy
pnpm run dokploy:start

# Desconectar do screen (deixa rodando)
# Pressione: Ctrl+A, depois D

# Para voltar à sessão depois
screen -r dokploy

# Para matar a sessão
screen -X -S dokploy quit
```

---

## ✅ Verificar Status Completo

```bash
# 1. Verificar containers Docker
docker ps

# Deve mostrar:
# - dokploy-postgres (up)
# - dokploy-redis (up)

# 2. Verificar PostgreSQL
docker exec -it dokploy-postgres psql -U dokploy -d dokploy -c "\dt"

# Deve listar várias tabelas (admin, application, etc)

# 3. Verificar Redis
docker exec -it dokploy-redis redis-cli ping

# Deve retornar: PONG

# 4. Verificar se aplicação está escutando na porta 3000
sudo netstat -tulpn | grep 3000

# Ou
sudo ss -tulpn | grep 3000

# Deve mostrar: node escutando na porta 3000

# 5. Testar localmente
curl localhost:3000

# Deve retornar HTML da página
```

---

## 🐛 Troubleshooting Adicional

### Erro: "tsx: not found" ainda aparece

```bash
# Instalar tsx globalmente
sudo npm install -g tsx

# Verificar
tsx --version
```

### Erro: Build fica travado ou VM trava

```bash
# 1. Adicionar swap (veja Passo 6)
# 2. Tentar build em partes:

# Build só do server
cd ~/dokploy
pnpm --filter=@dokploy/server build

# Build só do Next.js
pnpm --filter=./apps/dokploy run build-next

# Ou rodar em modo dev (sem build):
pnpm run dokploy:dev
```

### Erro: "Cannot connect to database"

```bash
# Verificar se PostgreSQL está rodando
docker ps | grep postgres

# Se não estiver, iniciar:
docker start dokploy-postgres

# Testar conexão
docker exec -it dokploy-postgres psql -U dokploy -d dokploy

# Se conectar, está OK. Digite \q para sair
```

### Erro: "Redis connection failed"

```bash
# Verificar se Redis está rodando
docker ps | grep redis

# Se não estiver, iniciar:
docker start dokploy-redis

# Testar
docker exec -it dokploy-redis redis-cli ping
```

### Erro: "Port 3000 already in use"

```bash
# Ver o que está usando a porta 3000
sudo lsof -i :3000

# Ou
sudo netstat -tulpn | grep 3000

# Matar processo
sudo kill -9 PID_DO_PROCESSO

# Ou mudar a porta no .env:
nano ~/dokploy/apps/dokploy/.env
# Alterar PORT=3000 para PORT=3001
```

### Build MUITO lento ou travando (e2-micro)

**Opção 1: Aumentar swap**
```bash
# Criar swap maior (4GB)
sudo swapoff -a
sudo rm /swapfile
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

**Opção 2: Usar modo dev (sem build)**
```bash
cd ~/dokploy
pnpm run dokploy:dev
```

**Opção 3: Fazer build com limite de memória**
```bash
# Limitar uso de memória do Node.js
export NODE_OPTIONS="--max-old-space-size=1024"
pnpm run dokploy:build
```

---

## 📊 Monitorar Recursos

```bash
# Ver uso em tempo real (instalar htop se necessário)
sudo apt install htop -y
htop

# Ou usar top
top

# Ver uso de disco
df -h

# Ver uso dos containers
docker stats

# Ver logs do sistema
journalctl -f
```

---

## 🎯 Resumo dos Comandos (Copiar e Colar)

```bash
# 1. Instalar build tools
sudo apt install -y build-essential python3 python3-pip pkg-config libsecret-1-dev

# 2. Limpar e reinstalar dependências
cd ~/dokploy
rm -rf node_modules apps/*/node_modules packages/*/node_modules
pnpm install --frozen-lockfile

# 3. Criar/verificar .env
cd ~/dokploy/apps/dokploy
cat > .env << 'EOF'
DATABASE_URL="postgres://dokploy:dokploy123@localhost:5432/dokploy"
PORT=3000
NODE_ENV=production
REDIS_HOST=localhost
EOF

# 4. Adicionar swap (se e2-micro)
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 5. Setup
cd ~/dokploy
pnpm run dokploy:setup

# 6. Build (ou use dev mode)
pnpm run dokploy:build
# OU modo dev (sem build):
# pnpm run dokploy:dev

# 7. Rodar com PM2
sudo npm install -g pm2
pm2 start --name dokploy "pnpm run dokploy:start"
pm2 save
pm2 startup
```

---

## 🆘 Se ainda assim não funcionar

### Alternativa: Usar instalador oficial

Se está muito complicado buildar do zero, use o instalador oficial que faz tudo automaticamente:

```bash
# Limpar tudo
cd ~
rm -rf dokploy
docker stop dokploy-postgres dokploy-redis
docker rm dokploy-postgres dokploy-redis
docker volume rm dokploy-postgres-data dokploy-redis-data

# Usar instalador oficial (recomendado)
curl -sSL https://dokploy.com/install.sh | sh
```

Isso vai:
- Instalar tudo via Docker (não precisa buildar)
- Configurar automaticamente
- Estar rodando em ~3-5 minutos

Mas se você **quer entender como funciona por dentro** (que é seu objetivo), continue com o build manual acima! 🚀

---

## ✅ Checklist Final

Antes de considerar tudo OK:

```
✅ build-essential instalado (make disponível)
✅ pnpm install concluído sem erros
✅ PostgreSQL container rodando (docker ps)
✅ Redis container rodando (docker ps)
✅ .env configurado corretamente
✅ Swap ativo (se e2-micro)
✅ Setup concluído (migrations rodaram)
✅ Build concluído (ou rodando em dev mode)
✅ Aplicação rodando (logs não mostram erros)
✅ Porta 3000 acessível (netstat/ss)
✅ http://IP:3000 abre no navegador
✅ PM2 gerenciando processo (opcional)
```

---

**Boa sorte! Qualquer erro que aparecer, me manda que te ajudo a debugar! 🚀**
