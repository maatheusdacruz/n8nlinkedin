# n8nlinkedin

Automação de fluxos com n8n integrado ao LinkedIn, rodando via Docker.

## Setup

```bash
cp .env.example .env
# Edite .env com suas credenciais
openssl rand -hex 32  # gere o N8N_ENCRYPTION_KEY
docker compose up -d
```

Acesse: http://localhost:5678

## Uso

1. Crie um usuário admin na primeira vez que acessar o n8n
2. Adicione as credenciais do LinkedIn em **Credentials** no n8n
3. Crie ou importe workflows de `/src/workflows/`
4. Exporte workflows pela interface do n8n e salve em `/src/workflows/` para versionamento

## Comandos

```bash
# Subir
docker compose up -d

# Ver logs
docker compose logs -f n8n

# Parar
docker compose down

# Parar e remover volumes (reset total)
docker compose down -v
```

## Arquitetura

Ver [docs/architecture.md](docs/architecture.md).
