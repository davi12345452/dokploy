# 🚀 Deploy Dokploy na GCP (Google Cloud Platform)

## 📋 Pré-requisitos
- Conta GCP ativa
- gcloud CLI instalado (opcional, pode fazer tudo pelo console)

---

## 1️⃣ Criar a VM

### Via Console Web (mais fácil)

1. Acesse: https://console.cloud.google.com/compute/instances
2. Clique em **"Criar Instância"**
3. Configure:

```
Nome: dokploy-server
Região: us-central1 (ou us-west1/us-east1 para free tier)
Zona: us-central1-a (qualquer)

Série da máquina: E2
Tipo: e2-small (2 vCPU, 2 GB RAM)
      ou e2-micro (free tier - 1 GB RAM)

Disco de inicialização:
  - SO: Ubuntu 24.04 LTS (ou 22.04)
  - Tipo: SSD persistente balanceado
  - Tamanho: 30 GB

Firewall:
  ✅ Permitir tráfego HTTP
  ✅ Permitir tráfego HTTPS
```

4. Clique em **"Criar"**

### Via gcloud CLI (alternativa)

```bash
# Free tier (e2-micro)
gcloud compute instances create dokploy-server \
  --zone=us-central1-a \
  --machine-type=e2-micro \
  --image-family=ubuntu-2404-lts-amd64 \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=30GB \
  --boot-disk-type=pd-balanced \
  --tags=http-server,https-server

# Ou e2-small (mais performática)
gcloud compute instances create dokploy-server \
  --zone=us-central1-a \
  --machine-type=e2-small \
  --image-family=ubuntu-2404-lts-amd64 \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=30GB \
  --boot-disk-type=pd-balanced \
  --tags=http-server,https-server
```

---

## 2️⃣ Configurar Firewall

### Via Console

1. Acesse: https://console.cloud.google.com/networking/firewalls
2. Clique em **"Criar regra de firewall"**

**Regra 1: HTTP**
```
Nome: allow-http
Destinos: Tags de destino especificadas
Tags de destino: http-server
Filtro de origem: IPv4 ranges
Intervalos de IP: 0.0.0.0/0
Protocolos e portas: tcp:80
```

**Regra 2: HTTPS**
```
Nome: allow-https
Destinos: Tags de destino especificadas
Tags de destino: https-server
Filtro de origem: IPv4 ranges
Intervalos de IP: 0.0.0.0/0
Protocolos e portas: tcp:443
```

**Regra 3: Dokploy Web UI**
```
Nome: allow-dokploy
Destinos: Tags de destino especificadas
Tags de destino: http-server
Filtro de origem: IPv4 ranges
Intervalos de IP: 0.0.0.0/0
Protocolos e portas: tcp:3000
```

### Via gcloud CLI

```bash
# HTTP
gcloud compute firewall-rules create allow-http \
  --allow tcp:80 \
  --target-tags http-server \
  --source-ranges 0.0.0.0/0

# HTTPS
gcloud compute firewall-rules create allow-https \
  --allow tcp:443 \
  --target-tags https-server \
  --source-ranges 0.0.0.0/0

# Dokploy UI (porta 3000)
gcloud compute firewall-rules create allow-dokploy \
  --allow tcp:3000 \
  --target-tags http-server \
  --source-ranges 0.0.0.0/0
```

---

## 3️⃣ Conectar na VM

### Via Console (SSH no navegador)
1. Vá em: https://console.cloud.google.com/compute/instances
2. Clique no botão **"SSH"** ao lado da sua VM
3. Aguarde abrir o terminal

### Via gcloud CLI
```bash
gcloud compute ssh dokploy-server --zone=us-central1-a
```

### Via SSH tradicional (com chave)
```bash
# Gerar chave se não tiver
ssh-keygen -t rsa -f ~/.ssh/gcp-dokploy -C "seu-usuario"

# Adicionar chave na VM (via console ou gcloud)
gcloud compute instances add-metadata dokploy-server \
  --zone=us-central1-a \
  --metadata-from-file ssh-keys=~/.ssh/gcp-dokploy.pub

# Conectar
ssh -i ~/.ssh/gcp-dokploy seu-usuario@IP_DA_VM
```

---

## 4️⃣ Instalar Dokploy

Após conectar via SSH, rode:

```bash
# 1. Atualizar sistema
sudo apt update && sudo apt upgrade -y

# 2. Instalar Dokploy (instala Docker automaticamente)
curl -sSL https://dokploy.com/install.sh | sh

# O script vai:
# - Instalar Docker
# - Instalar Docker Compose
# - Baixar e rodar Dokploy
# - Criar PostgreSQL e Redis automaticamente
# - Configurar Traefik (reverse proxy)
```

Aguarde de **3-5 minutos** para instalação completa.

---

## 5️⃣ Acessar Dokploy

### Obter IP da VM

```bash
# Dentro da VM
curl ifconfig.me

# Ou via gcloud
gcloud compute instances describe dokploy-server \
  --zone=us-central1-a \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)'
```

### Acessar Web UI

```
http://SEU_IP:3000
```

Na primeira vez:
1. Vai pedir para criar usuário admin
2. Configure email e senha
3. Pronto! 🎉

---

## 6️⃣ Configurar Domínio (Opcional)

Se você tem um domínio:

### 1. Criar IP Estático

```bash
# Reservar IP estático
gcloud compute addresses create dokploy-ip --region=us-central1

# Obter o IP
gcloud compute addresses describe dokploy-ip --region=us-central1

# Atribuir à VM
gcloud compute instances delete-access-config dokploy-server \
  --zone=us-central1-a \
  --access-config-name="external-nat"

gcloud compute instances add-access-config dokploy-server \
  --zone=us-central1-a \
  --access-config-name="external-nat" \
  --address=dokploy-ip
```

### 2. Configurar DNS

No seu provedor de domínio (Cloudflare, Route53, etc):

```
Tipo: A
Nome: dokploy (ou @)
Valor: SEU_IP_ESTATICO
TTL: 300
```

### 3. Configurar SSL no Dokploy

Após DNS propagar (5-30 min):
1. Acesse Dokploy UI
2. Vá em **Settings → Server → Domain**
3. Configure seu domínio
4. Dokploy vai gerar SSL automaticamente (Let's Encrypt)

---

## 7️⃣ Verificar Status

```bash
# Verificar containers rodando
sudo docker ps

# Você deve ver:
# - dokploy (aplicação principal)
# - dokploy-postgres
# - dokploy-redis
# - traefik (reverse proxy)

# Ver logs do Dokploy
sudo docker logs dokploy -f

# Ver logs do Traefik
sudo docker logs traefik -f
```

---

## 📊 Monitoramento de Recursos

```bash
# Ver uso de CPU/RAM
htop

# Ou
sudo docker stats

# Espaço em disco
df -h
```

---

## 🛑 Parar/Reiniciar Dokploy

```bash
# Parar
sudo docker stop dokploy

# Iniciar
sudo docker start dokploy

# Reiniciar tudo
sudo systemctl restart docker
```

---

## 💰 Custos Estimados (GCP)

### e2-micro (Free Tier eligible)
```
VM: $0/mês (free tier sempre grátis em regiões elegíveis)
Disco: 30 GB SSD = ~$3/mês
IP Estático: $0 (se VM está rodando)
Tráfego: 1 GB saída/mês grátis, depois $0.12/GB

Total: ~$3-5/mês para uso leve
```

### e2-small (Pago)
```
VM: ~$12-15/mês
Disco: 30 GB SSD = ~$3/mês
IP Estático: $0 (se VM está rodando)
Tráfego: Mesmos valores acima

Total: ~$15-20/mês
```

### Dicas para economizar
- Use e2-micro no free tier (sempre grátis)
- Escolha regiões us-central1, us-west1 ou us-east1
- Use disco HDD Standard em vez de SSD (mais barato, mas mais lento)
- Desligue a VM quando não estiver usando (paga só disco)

---

## 🔧 Troubleshooting

### Dokploy não inicia

```bash
# Verificar logs
sudo docker logs dokploy

# Verificar se Docker está rodando
sudo systemctl status docker

# Reiniciar Docker
sudo systemctl restart docker
```

### Não consigo acessar porta 3000

```bash
# Verificar firewall
gcloud compute firewall-rules list

# Verificar se porta está aberta
sudo netstat -tulpn | grep 3000

# Testar localmente
curl localhost:3000
```

### Sem espaço em disco

```bash
# Limpar containers não usados
sudo docker system prune -a

# Limpar volumes órfãos
sudo docker volume prune

# Ver o que está ocupando espaço
sudo du -sh /var/lib/docker/*
```

### PostgreSQL não conecta

```bash
# Verificar se container está rodando
sudo docker ps | grep postgres

# Ver logs
sudo docker logs dokploy-postgres

# Conectar manualmente
sudo docker exec -it dokploy-postgres psql -U dokploy
```

---

## 🔐 Segurança (Importante!)

### 1. Firewall mais restritivo (opcional)

Se você quer acessar só do seu IP:

```bash
# Descobrir seu IP
curl ifconfig.me

# Criar regra só para seu IP
gcloud compute firewall-rules create allow-dokploy-myip \
  --allow tcp:3000 \
  --source-ranges SEU_IP/32 \
  --target-tags http-server

# Remover regra antiga (aberta para todos)
gcloud compute firewall-rules delete allow-dokploy
```

### 2. Configurar senha forte no Dokploy

Use senha com:
- 12+ caracteres
- Letras maiúsculas e minúsculas
- Números
- Símbolos

### 3. Atualizar sistema regularmente

```bash
# Agendar updates automáticos
sudo apt install unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades
```

### 4. Configurar SSL (Let's Encrypt)

Após configurar domínio, Dokploy gera SSL automaticamente.

---

## 📚 Próximos Passos

1. ✅ Explorar interface do Dokploy
2. ✅ Testar deploy de uma app simples (Node.js, Python, etc)
3. ✅ Configurar notificações (Discord, Slack)
4. ✅ Testar backups
5. ✅ Explorar integrações com Git (GitHub, GitLab)

---

## 📖 Documentação Oficial

- Dokploy Docs: https://docs.dokploy.com
- GCP Compute Engine: https://cloud.google.com/compute/docs
- Docker Docs: https://docs.docker.com

---

## 🆘 Precisa de Ajuda?

- Discord Dokploy: https://discord.gg/2tBnJ3jDJc
- GitHub Issues: https://github.com/Dokploy/dokploy/issues
- GCP Support: https://cloud.google.com/support
