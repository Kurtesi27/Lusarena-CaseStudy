# Modelo de Dados e Transações

## Entidades Principais
- **Identidade e equipas:** `User`, `Team` (relação N:M) e ligações de perfil externo.
- **Competição e *rating*:** `Game`, `UserGameElo` (segmentado por jogo), `EloHistory` (auditoria incremental), `Tournament`, `TournamentParticipant`, `Match`, `MatchParticipant`.
- **Arbitragem:** `Dispute`, `Evidence` (metadados + hash + referência ao *object store*).
- **Financeiro:** `Wallet` (saldo corrente vs. reservado) e `Transaction` (*ledger* auditável).

## *Enums* Operacionais
- Estados de torneio (`TournamentStatus`) e de partida (`MatchStatus`), além de estados de disputa (`OPEN`, `UNDER_REVIEW`, `RESOLVED`).

## Atomicidade com Prisma (`$transaction`)
Operações multi-tabela críticas — como encerrar uma partida, atualizar `UserGameElo` e inserir em `EloHistory`, ou reter/liquidar saldos de inscrição — são encapsuladas em transações atómicas para garantir propriedades ACID e *rollback* em falha.

## Roadmap / Futuro
- Índices e *cache* externo (Redis) para consultas de leitura de alta frequência.
