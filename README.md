# Bootcamp Node.js - Docker Deploy

Esta branch contém o pipeline de CI/CD para deploy da aplicação Node.js em um container Docker.

## 📋 Pré-requisitos

- GitLab Runner configurado com executor Docker
- Acesso ao GitLab Container Registry
- Docker instalado no ambiente de deploy

## 🚀 Pipeline

O pipeline possui 3 estágios:

### 1. Test
- Executa os testes da aplicação com Jest
- Usa imagem `node:20.7.0-alpine3.17`

### 2. Build
- Constrói a imagem Docker da aplicação
- Faz push para o GitLab Container Registry
- Cria duas tags: `commit-sha` e `latest`

### 3. Deploy
- Faz pull da imagem do registry
- Para e remove container anterior (se existir)
- Executa novo container na porta 3000

## 🔧 Configuração

### Variáveis de CI/CD (já configuradas automaticamente pelo GitLab)
- `CI_REGISTRY` - URL do Container Registry
- `CI_REGISTRY_USER` - Usuário do registry
- `CI_REGISTRY_PASSWORD` - Senha do registry
- `CI_REGISTRY_IMAGE` - Caminho completo da imagem

### Deploy Manual (Opcional)

Se quiser fazer deploy manual:

```bash
# Login no registry
docker login registry.gitlab.com

# Pull da imagem
docker pull $CI_REGISTRY_IMAGE:latest

# Executar container
docker run -d --name bootcamp-app -p 3000:3000 $CI_REGISTRY_IMAGE:latest
```

## 📦 Estrutura do Projeto

```
.
├── .gitlab-ci.yml          # Pipeline de CI/CD
├── Dockerfile              # Imagem Docker da aplicação
├── app/
│   ├── index.html         # Frontend
│   ├── server.js          # Servidor Express
│   ├── server.test.js     # Testes
│   └── package.json       # Dependências
└── README.md              # Esta documentação
```

## 🌐 Acessando a Aplicação

Após o deploy, a aplicação estará disponível em:
- http://localhost:3000 (se rodando localmente)
- Ou no endereço IP do servidor onde o container foi deployado

## 📝 Notas

- O pipeline só executa build e deploy quando há commits na branch `docker-deploy`
- O container é nomeado como `bootcamp-app`
- A porta 3000 do container é mapeada para a porta 3000 do host
