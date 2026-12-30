# Máquinas de Estados

## `TournamentStatus`
Ciclo de vida operacional de um torneio:
- `PENDING`: criado e em configuração.
- `OPEN_REGISTRATION`: inscrições abertas dentro da janela temporal e lotação.
- `IN_PROGRESS`: fases eliminatórias/competitivas em curso.
- `COMPLETED`: encerrado com atribuição de prémios.
- `CANCELLED`: anulado por decisão administrativa ou logística.

## `MatchStatus`
Ciclo de vida de cada partida individual:

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> IN_PROGRESS: Check-in / Ready completo
    PENDING --> CANCELLED: Cancelamento / W.O.
    IN_PROGRESS --> WAITING: Consenso nos resultados
    IN_PROGRESS --> DISPUTED: Divergência / Denúncia
    IN_PROGRESS --> CANCELLED: Interrupção técnica / Staff
    WAITING --> COMPLETED: Janela de 5 min sem contestação
    WAITING --> DISPUTED: Contestação dentro do prazo
    DISPUTED --> COMPLETED: Resolução do moderador
    DISPUTED --> CANCELLED: Fraude comprovada / Invalidação
    COMPLETED --> [*]
    CANCELLED --> [*]
