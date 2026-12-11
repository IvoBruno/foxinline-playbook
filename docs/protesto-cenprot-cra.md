[← Voltar ao índice](../README.md)

# Protesto, CENPROT e CRA

Configurações e correções envolvendo protesto de títulos, CENPROT e CRA.

## Integração RESOLVE / CENPROT

1. Acesse **Nome do Cartório → Integrações**.
2. Habilitar e incluir a chave da API.

## Título = Protesto (Status Incorreto)

1. Tentar primeiro: **Ações → Recalcular gratuitos**.
2. Caso o passo acima não funcione:
   - Acessar **Editar → Cadastrar todos os atos de novo**.
   - `APTO` → valor do processo.
   - `TXE` → valor aparece no processo.

## Alteração do Livro de um Protesto

> [!NOTE]
> Teve que ser feita via banco de dados.

## Retorno de Títulos (Apontamentos)

- **CENPROT**: **CENPROT → Status → Situação envio andamento → Aguardando envio**
- **CRA**: **CRA → Retorno → Status → Situação envio protesto → Aguardando envio**

## Título / Apontamento Devolvido por Engano

**Ações → Cancelar devolução**.
