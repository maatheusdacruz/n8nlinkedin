# Project Context

Este documento fornece contexto completo do projeto para qualquer agente de IA (especialmente Claude) que esteja trabalhando neste repositório.

Leia este arquivo antes de fazer qualquer alteração no projeto.

---

# Objetivo do Projeto

Este projeto está sendo desenvolvido com assistência de IA.  
O objetivo é manter um código organizado, bem documentado e evolutivo.

A IA deve sempre:

- Entender o contexto do projeto antes de modificar código
- Manter a documentação atualizada
- Registrar dependências e requisitos
- Fazer mudanças claras e bem estruturadas

---

# Estrutura Esperada do Projeto

A estrutura pode evoluir, mas normalmente deve seguir algo parecido com:
/src
/docs
/tests
README.md
requires.md
context.md


Se novas pastas forem necessárias, crie-as de forma organizada.

---

# Regras Obrigatórias para o Claude

Sempre siga estas regras ao trabalhar neste projeto.

## 1. Atualizar README.md

Sempre que fizer qualquer mudança relevante:

Atualize o `README.md` incluindo:

- descrição da funcionalidade
- como usar
- exemplos de uso (quando necessário)
- mudanças na arquitetura
- instruções de setup se mudarem

O README deve sempre refletir o estado atual do projeto.

---

## 2. Atualizar requires.md

Sempre que:

- adicionar dependências
- adicionar bibliotecas
- adicionar serviços externos
- alterar requisitos do projeto

Atualize o arquivo `requires.md`.

Este arquivo deve conter:

- dependências
- serviços externos
- ferramentas necessárias
- versões importantes
- qualquer requisito técnico para rodar o projeto

---

# Como Trabalhar no Código

Ao implementar algo:

1. Entenda o problema
2. Faça mudanças mínimas necessárias
3. Evite quebrar funcionalidades existentes
4. Prefira código simples e legível
5. Evite overengineering

---

# Boas Práticas

Sempre que possível:

- escreva código modular
- mantenha funções pequenas
- nomeie variáveis claramente
- comente partes complexas

---

# Quando Criar Documentação

Crie documentação extra quando:

- surgir uma arquitetura mais complexa
- for necessário explicar fluxos
- existirem integrações externas

Essa documentação pode ir em:
/docs


---

# Testes

Se o projeto possuir testes:

- atualize testes quando modificar comportamento
- crie testes para novas funcionalidades importantes

---

# Regra de Ouro

Sempre mantenha estes arquivos atualizados:

- `README.md`
- `requires.md`

Eles são a fonte principal de entendimento do projeto.

---

# Antes de Finalizar Qualquer Mudança

Sempre verifique:

- README.md precisa ser atualizado?
- requires.md precisa ser atualizado?
- o código continua funcionando?
- a estrutura do projeto continua organizada?

---

# Observação

Se algo no projeto não estiver claro:

- documente no README
- faça suposições razoáveis
- evite remover código sem entender o impacto
