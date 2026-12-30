# Pipeline de Disputas e Triagem com IA

## Princípios de Engenharia
- **Segregação de armazenamento:** ficheiros binários (capturas, *logs*) vão para o **MinIO** (S3); o **PostgreSQL** guarda metadados, `evidenceUrl`, hash criptográfico (`evidenceHash`) e pareceres de IA.
- **Deduplicação e imutabilidade:** verificação de hashes SHA-256 existentes bloqueia reutilização de provas em partidas distintas e impede edição pós-submissão.
- **Revisão humana soberana:** a IA atua apenas como triagem consultiva; sanções, reembolsos (`RESOLVED_REFUND`) ou encerramentos (`RESOLVED` / `REJECTED`) exigem decisão humana no *backoffice*.

## Fluxo de Processamento
1. Submissão de disputa/evidência em `apps/web` e receção em `apps/api`.
2. Persistência do binário no MinIO e registo de metadados + SHA-256 no PostgreSQL.
3. Execução assíncrona em `gemini-evidence.service.ts`: sanitização, composição dinâmica de *prompt*, chamada à API Gemini e *parsing*/normalização para JSON estruturado.
4. Apresentação do resumo e indicadores de confiança ao moderador para deliberação final.

## Roadmap / Futuro
- Modelos preditivos de deteção de fraude em paralelo com a triagem textual/visual.
