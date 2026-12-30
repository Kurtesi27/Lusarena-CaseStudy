# Arquitetura e Infraestrutura

## Topologia de Monorepo
O projeto organiza-se em dois módulos aplicacionais principais num repositório unificado:
- **`apps/web`**: camada de apresentação em **Next.js (App Router)** com **TypeScript** e **Tailwind CSS**.
- **`apps/api`**: servidor e lógica de domínio em **Node.js**, expondo rotas HTTP/REST e encapsulando regras de torneios, *lobbies*, *matchmaking*, Elo e arbitragem.

## Server Components vs. Client Components
- **Server Components:** usados em vistas estruturais, listagens públicas e páginas informativas para reduzir o *bundle* JS enviado ao cliente e aproveitar renderização no servidor.
- **Client Components (`use client`):** usados em fluxos interativos (contadores decrescentes de *lobby*, reporte de resultados, modais de inscrição e submissão de evidências).
- **Consistência visual:** centralizada através de *tokens* globais (`GLOBALS.CSS`) e utilitários Tailwind CSS.

## Infraestrutura Local e Contentorização
A orquestração local via **Docker Compose** isola os serviços de suporte em rede privada com volumes persistentes:
- **PostgreSQL 16-Alpine** (porta `5432`, volume `postgres_data`): persistência relacional e transações ACID.
- **MinIO** (portas `9000` para API S3 e `9001` para consola administrativa, volume `minio_data`): armazenamento imutável de ficheiros de evidência.

## Integrações Externas e Fronteiras de Segurança
- **Google Gemini API:** triagem consultiva de evidências textuais/visuais via `gemini-evidence.service.ts`.
- **Stripe API:** processamento de depósitos via *Payment Intents* e reconciliação assíncrona por *webhooks* (componente atribuída a outro estagiário; exige validação de assinatura, idempotência e *retries*).
- **Segredos:** injetados por variáveis de ambiente (`.env` fora do controlo de versões; `NEXT_PUBLIC_*` restrito ao cliente).

## Roadmap / Futuro
- Substituição de contentores locais por serviços geridos em produção.
- **WebSockets** para *broadcast* de estados de *match* e *brackets*.
- **Redis** para *cache* de leituras intensivas.
- **Prometheus + Grafana** para telemetria e métricas de *queries*/APIs.
