# ADR 0001: Segregação de Provas no MinIO com Deduplicação SHA-256

- **Estado:** Aceite
- **Contexto:** Disputas em torneios exigem anexar capturas e *logs* imutáveis sem degradar a base de dados relacional nem permitir reutilização de provas antigas.
- **Decisão:** Guardar binários num *object store* compatível com S3 (**MinIO**) e manter no **PostgreSQL** apenas metadados, referência lógica e hash **SHA-256** para bloqueio de duplicados.
- **Alternativas consideradas:**
  - Guardar *blobs* diretamente no PostgreSQL (rejeitado por impacto em *indexação*, *backups* e latência).
  - Depender exclusivamente de *bucket* cloud externo durante o desenvolvimento (rejeitado para manter reprodutibilidade local via Docker).
- **Trade-offs:** Maior complexidade operacional (dois serviços a orquestrar e consistência entre metadados e objeto), compensada por isolamento, auditoria e desempenho.
