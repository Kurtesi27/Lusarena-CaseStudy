# ADR 0002: Transações Atómicas no Prisma para Encerramento de Partidas e Elo

- **Estado:** Aceite
- **Contexto:** A conclusão de um *match* exige alterar o estado da partida, recalcular *ratings* e gravar o histórico de forma consistente sob concorrência.
- **Decisão:** Agrupar mutações de partida, `UserGameElo` e `EloHistory` dentro de transações atómicas (`$transaction`) com esquema tipado no Prisma.
- **Alternativas consideradas:**
  - Escritas sequenciais independentes com compensação manual (rejeitado pelo risco de estados parciais em falhas de rede).
- **Trade-offs:** Contenção de bloqueios em picos de concorrência (mitigável no futuro com filas/particionamento e *cache* de leitura).
