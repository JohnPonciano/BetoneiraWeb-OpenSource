# Web3Driver - Rede Descentralizada de Sites

[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-green.svg)](https://fastapi.tiangolo.com)
[![IPFS](https://img.shields.io/badge/IPFS-Integrado-orange.svg)](https://ipfs.io)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **MVP de rede descentralizada inspirada no Nostr, focada em preservação cultural digital**

## 🎯 Visão Geral

O Web3Driver é uma rede descentralizada que permite aos usuários publicar sites (HTML, CSS, JS ou ZIP) de forma permanente e acessível, sem depender de servidores centralizados. Inspirado no protocolo Nostr, mas focado na preservação cultural digital.

### ✨ Características Principais

- **🌐 Descentralizado**: Sites armazenados em IPFS, não em servidores centralizados
- **🔒 Imutável**: Cada site recebe um hash único SHA-256
- **📚 Preservação Cultural**: Foco em conteúdo cultural e educacional
- **🚫 Moderação**: Sistema de blacklist para conteúdo inadequado
- **🔍 Indexação**: API pública para descoberta de sites
- **⚡ Rápido**: MVP simples e eficiente

## 🚀 Quick Start

### Pré-requisitos

- Python 3.11+
- Node IPFS local
- Git

### Instalação

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/web3driver.git
cd web3driver

# Instale as dependências
pip install -r requirements.txt

# Configure o IPFS (se ainda não tiver)
ipfs init
ipfs daemon &

# Inicie a API
python -m app.main
```

A API estará disponível em `http://localhost:9007`

### Primeiro Upload

```bash
# Via CLI
web3driver upload meu-site.html --title "Meu Primeiro Site" --tags "cultura,arte"

# Via API
curl -X POST "http://localhost:9007/api/v1/upload" \
  -F "file=@meu-site.html" \
  -F "title=Meu Primeiro Site" \
  -F "tags=cultura,arte"
```

## 📖 Documentação

### 📋 Funcionalidades do MVP

#### 1. **Upload de Sites**
- Aceita arquivos HTML, CSS, JS ou ZIP
- Validação automática de tipos MIME
- Limite de tamanho: 10MB
- Geração de hash SHA-256 único

#### 2. **Armazenamento Descentralizado**
- Upload automático para rede IPFS
- Verificação de disponibilidade
- Fallback para múltiplos nodes IPFS
- Metadados salvos localmente (SQLite)

#### 3. **Indexação e Listagem**
- API REST para listar todos os sites
- Filtros por tags, autor, data
- Paginação automática
- Busca por hash específico

#### 4. **Sistema de Blacklist**
- Lista de hashes bloqueados
- API para adicionar/remover da blacklist
- Filtros automáticos na listagem
- Logs de ações de moderação

#### 5. **Metadados Essenciais**
Cada site indexado contém:
- **Título**: Extraído automaticamente ou fornecido
- **Autor**: Chave pública Ed25519
- **Hash**: SHA-256 do arquivo
- **Tags**: Categorização do conteúdo
- **Timestamp**: Data de criação
- **IPFS Hash**: Localização na rede IPFS

## 🛠️ API Reference

### Base URL
```
http://localhost:9007/api/v1
```

### Endpoints Principais

#### `POST /upload`
Upload de site para a rede

**Request:**
```bash
curl -X POST "http://localhost:9007/api/v1/upload" \
  -F "file=@site.html" \
  -F "title=Título do Site" \
  -F "tags=cultura,arte" \
  -F "description=Descrição opcional"
```

**Response:**
```json
{
  "success": true,
  "data": {
    "hash": "a1b2c3d4e5f6...",
    "ipfs_hash": "QmHashDoIPFS...",
    "title": "Título do Site",
    "created_at": 1703123456,
    "size_bytes": 1024
  }
}
```

#### `GET /sites`
Lista sites indexados

**Query Parameters:**
- `page` (int): Página (default: 1)
- `limit` (int): Itens por página (default: 20)
- `tags` (string): Filtro por tags (separadas por vírgula)
- `author` (string): Filtro por chave pública do autor

**Example:**
```bash
curl "http://localhost:9007/api/v1/sites?page=1&limit=10&tags=cultura"
```

#### `GET /sites/{hash}`
Detalhes de um site específico

#### `POST /blacklist`
Adicionar hash à blacklist

#### `DELETE /blacklist/{hash}`
Remover hash da blacklist

## 💻 CLI (Command Line Interface)

### Instalação da CLI
```bash
pip install web3driver
```

### Comandos Principais

#### Upload de Site
```bash
# Upload básico
web3driver upload site.html

# Upload com metadados
web3driver upload site.html \
  --title "Meu Site Cultural" \
  --tags "cultura,arte,historia" \
  --description "Site sobre arte brasileira"
```

#### Listar Sites
```bash
# Listar todos
web3driver list

# Com filtros
web3driver list --limit 10 --tags "cultura,arte"

# Por autor
web3driver list --author "chave_publica_do_autor"
```

#### Gerenciar Blacklist
```bash
# Adicionar à blacklist
web3driver blacklist add a1b2c3d4e5f6... --reason "Conteúdo inadequado"

# Remover da blacklist
web3driver blacklist remove a1b2c3d4e5f6...

# Listar blacklist
web3driver blacklist list
```

## 🏗️ Arquitetura

### Componentes Principais

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   API REST      │    │  File Processor │    │   IPFS Client   │
│   (FastAPI)     │◄──►│                 │◄──►│                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Metadata Manager│    │  Validation     │    │   IPFS Network  │
│   (SQLite)      │    │  & Hashing      │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │
         ▼
┌─────────────────┐
│ Blacklist       │
│ Manager         │
└─────────────────┘
```

### Fluxo de Dados

1. **Upload** → Validação de arquivo
2. **Processamento** → Extração de metadados + Hash SHA-256
3. **IPFS Upload** → Envio para rede descentralizada
4. **Registro** → Salvar metadados no SQLite
5. **Indexação** → Disponibilizar via API

### Schema de Dados

#### Site Schema
```json
{
  "id": "sha256_hash_do_arquivo",
  "kind": "website",
  "pubkey": "chave_publica_ed25519",
  "created_at": 1703123456,
  "content": {
    "title": "Título do Site",
    "description": "Descrição opcional",
    "tags": ["cultura", "arte", "historia"],
    "ipfs_hash": "QmHashDoIPFS",
    "file_type": "html",
    "size_bytes": 1024
  },
  "sig": "assinatura_ed25519"
}
```

## 🔧 Configuração

### Variáveis de Ambiente

Crie um arquivo `.env`:

```env
# IPFS Configuration
IPFS_NODE_URL=http://localhost:5001
IPFS_GATEWAY_URL=http://localhost:8080

# Database
DATABASE_PATH=./data/sites.db

# API Configuration
API_PORT=9007
API_HOST=0.0.0.0

# Upload Limits
UPLOAD_MAX_SIZE=10485760  # 10MB
ALLOWED_EXTENSIONS=html,css,js,zip

# Security
SECRET_KEY=sua_chave_secreta_aqui
```

### Configuração do IPFS

```bash
# Inicializar IPFS
ipfs init

# Configurar para aceitar conexões externas
ipfs config Addresses.API /ip4/0.0.0.0/tcp/5001
ipfs config Addresses.Gateway /ip4/0.0.0.0/tcp/8080

# Iniciar daemon
ipfs daemon
```

## 🧪 Desenvolvimento

### Estrutura do Projeto

```
web3driver/
├── app/
│   ├── api/                 # Endpoints FastAPI
│   │   ├── upload.py
│   │   ├── sites.py
│   │   └── blacklist.py
│   ├── core/                # Lógica de negócio
│   │   ├── ipfs_client.py
│   │   ├── file_processor.py
│   │   └── metadata_manager.py
│   ├── models/              # Schemas Pydantic
│   │   ├── site.py
│   │   └── blacklist.py
│   ├── utils/               # Utilitários
│   │   ├── crypto.py
│   │   └── validation.py
│   └── main.py              # Aplicação principal
├── cli/                     # Interface CLI
│   └── web3driver.py
├── tests/                   # Testes
├── docs/                    # Documentação
├── requirements.txt         # Dependências Python
└── README.md               # Este arquivo
```

### Executar em Desenvolvimento

```bash
# Instalar dependências de desenvolvimento
pip install -r requirements-dev.txt

# Executar testes
pytest tests/

# Executar com hot reload
uvicorn app.main:app --reload --port 9007

# Executar CLI
python -m cli.web3driver --help
```

### Contribuindo

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`)
3. Commit suas mudanças (`git commit -am 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/nova-feature`)
5. Abra um Pull Request

## 🗺️ Roadmap

### Fase 1 - MVP (4-6 semanas)
- [x] Estrutura base do projeto
- [ ] API de upload básica
- [ ] Integração IPFS
- [ ] Sistema de metadados
- [ ] Blacklist simples
- [ ] CLI básico

### Fase 2 - Melhorias (2-3 semanas)
- [ ] Busca avançada
- [ ] Sistema de tags melhorado
- [ ] API de estatísticas
- [ ] Interface web simples
- [ ] Cache de metadados

### Fase 3 - Federado (4-6 semanas)
- [ ] Múltiplos relays
- [ ] Sincronização entre relays
- [ ] Sistema de reputação
- [ ] Cache distribuído
- [ ] Protocolo de descoberta

## 🔒 Segurança

### Assinaturas Digitais
- **Algoritmo**: Ed25519
- **Chaves**: 32 bytes
- **Assinatura**: 64 bytes
- **Verificação**: Automática em todos os uploads

### Validação de Conteúdo
- Verificação de tipos MIME
- Sanitização de metadados
- Rate limiting na API
- Validação de tamanho de arquivo

### Blacklist
- Hash-based blocking
- Logs de moderação
- Reversibilidade de ações
- Auditoria de mudanças

## 📊 Monitoramento

### Métricas Disponíveis
- Total de sites indexados
- Uploads por minuto
- Status da conectividade IPFS
- Sites na blacklist
- Uso de espaço em disco

### Health Check
```bash
curl http://localhost:9007/health
```

## 🤝 Comunidade

- **GitHub**: [Issues](https://github.com/seu-usuario/web3driver/issues)
- **Discord**: [Canal da Comunidade](https://discord.gg/web3driver)
- **Documentação**: [Wiki](https://github.com/seu-usuario/web3driver/wiki)

## 📄 Licença

Este projeto está licenciado sob a Licença MIT - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 🙏 Agradecimentos

- [Nostr](https://nostr.com/) - Inspiração para o protocolo
- [IPFS](https://ipfs.io/) - Rede de armazenamento descentralizada
- [FastAPI](https://fastapi.tiangolo.com/) - Framework web moderno
- Comunidade de desenvolvedores Web3

---

**Desenvolvido com ❤️ para preservação cultural digital**

> **AVISO LEGAL**: Execute apenas em ativos com permissão explícita. Não execute comandos destrutivos sem autorização por escrito.
