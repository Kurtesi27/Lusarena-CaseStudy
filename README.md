# LUSARENA — Architecture & Engineering Case Study

> **Aviso de confidencialidade:** Este repositório é exclusivamente documental (*case study* de engenharia) baseado no relatório de estágio curricular de Licenciatura em Engenharia Informática (ISEC, 2026). **Não contém código-fonte proprietário**, migrações, *seeds*, credenciais, variáveis de ambiente, identificadores fiscais ou contactos internos da entidade acolhedora.

## Visão Geral
A **LUSARENA** é uma plataforma web *full-stack* para gestão e participação em competições online de *esports* (torneios solo/equipas e *Battle Royale*, *lobbies*, *matchmaking*, carteira/ledger transacional e arbitragem de disputas), concebida sob uma arquitetura de **monorepo** com `apps/web` (Next.js App Router) e `apps/api` (Node.js).

## Responsabilidades Técnicas do Autor
- **Módulo de Torneios e Lobbies (*Full-Stack*):** modelação relacional, fluxos de inscrição, gestão de estados de *lobby*, visualização de *brackets* e modo *Battle Royale*.
- **Motor de Classificação Dinâmica (Elo):** algoritmo linear adaptativo com *clamping* `[10, 40]`, piso mínimo de `500`, suporte a média de equipa, variante *Battle Royale* e registo histórico (`EloHistory`).
- **Pipeline de Arbitragem com IA:** serviço de triagem assistida (`gemini-evidence.service.ts`) sobre evidências textuais/visuais, integrado com segregação PostgreSQL/MinIO e deduplicação via SHA-256.
- **Gestão de Identidade e Perfis (Co-autoria):** modelação partilhada de utilizadores, *onboarding* e perfis públicos acoplados ao histórico competitivo.

> **Nota de escopo:** O módulo financeiro de integração com a Stripe e fluxos complementares foram assegurados por outro membro da equipa de estágio; a integração final foi validada em ambiente contentorizado.

## Arquitetura (Visão Geral)

```mermaid
flowchart LR
    Client["Browser / Cliente Web"] -->|HTTP / REST| Web["apps/web (Next.js App Router)"]
    Web -->|HTTP / REST| API["apps/api (Node.js)"]
    API -->|Prisma ORM| PG["PostgreSQL 16-Alpine"]
    API -->|S3 API / SHA-256| MinIO["MinIO Object Storage"]
    API -->|Prompts / JSON| Gemini["Google Gemini API"]
    API -->|Payment Intents / Webhooks| Stripe["Stripe API (co-autoria)"]
