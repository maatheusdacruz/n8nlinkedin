# requires.md

## Dependências

| Ferramenta | Versão | Descrição |
|------------|--------|-----------|
| Docker | 24+ | Runtime de containers |
| Docker Compose | v2+ | Orquestração local |

## Serviços (containers)

| Serviço | Imagem | Porta |
|---------|--------|-------|
| n8n | n8nio/n8n:latest | 5678 |
| PostgreSQL | postgres:16-alpine | interno |

## Serviços Externos

- **LinkedIn API v2** — requer app registrado em https://developer.linkedin.com com permissões adequadas

## Variáveis de Ambiente

Ver `.env.example` para lista completa. Obrigatórias:
- `POSTGRES_PASSWORD` — senha do banco
- `N8N_ENCRYPTION_KEY` — chave de criptografia das credenciais (gerar com `openssl rand -hex 32`)
