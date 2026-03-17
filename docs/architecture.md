# Arquitetura

## Visão Geral

```
[n8n] ──► [LinkedIn API]
  │
  └──► [PostgreSQL]
```

## Componentes

### n8n
- Plataforma de automação de workflows
- Interface web em `http://localhost:5678`
- Workflows exportados em `/src/workflows/`

### PostgreSQL
- Banco de dados do n8n (credenciais, workflows, execuções)
- Não exposto externamente

## Fluxo de Dados

1. Workflows são criados/editados na interface do n8n
2. Exportar workflows como JSON para `/src/workflows/` para versionamento
3. Credenciais do LinkedIn são armazenadas criptografadas no n8n (nunca em arquivos)

## LinkedIn

A integração com LinkedIn pode ser feita via:
- **n8n LinkedIn node** (nativo) — operações básicas de perfil e posts
- **HTTP Request node** — chamadas diretas à LinkedIn API v2
- **Webhook** — receber eventos externos que disparam workflows
