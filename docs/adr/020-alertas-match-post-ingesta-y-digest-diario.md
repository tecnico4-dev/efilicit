# 020 - Alertas: match post-ingesta + digest diario; despertador = cron externo

**Fecha:** 2026-10-28 (reescritura; decisión match/digest 2026-10-27)

**Estado:** Aceptado

**Reemplaza:** Ninguno (complementa / actualiza cadencias de [005](005-ingesta-actions-manual-first-cron-off.md); cierra la evolución prevista en [012](012-digest-email-job-python-sin-edge-function.md); sustituye la confianza en `on.schedule` de GitHub para ingest/alertas)

**Reemplazado por:** Ninguno

---

## Contexto

Un único job que hacía **match → cola → envío** acoplaba dos ritmos y usaba `since_days` como proxy flojo de “esta corrida”.

Se separaron dos jobs (match post-ingesta / digest solo envío) con ventana `source_sync` + `updated_at`.

En producción, los `on.schedule` nativos de GitHub **no dispararon** de forma fiable (best-effort: retrasos o drops sin run). Por eso el despertador es un **cron externo** que llama `workflow_dispatch` vía API; Actions sigue ejecutando el trabajo con los secrets del repo.

## Decisión

### Orquestación (despertador)

- **Reloj:** servicio externo (p. ej. [cron-job.org](https://cron-job.org)) → `POST .../actions/workflows/<file>/dispatches` con PAT (`actions:write`).
- **Trabajo:** GitHub Actions (`workflow_dispatch` + secrets). Los YAML de ingest/alertas **no** llevan `on.schedule`.
- Procedimiento: [docs/runbooks/external-cron-dispatch.md](../runbooks/external-cron-dispatch.md); prueba local: `scripts/dispatch-workflow.sh`.

### Dos jobs de Actions (producto)

| Job | Workflow | Cadencia estable (UTC) | Qué hace |
|---|---|---|---|
| Match → cola | `alerts-match.yml` | diario `07:15` (tras bloque de ingestas) | Evalúa alertas activas; encola en `notification_queue`. **No** envía email. |
| Drain → Resend | `alerts-digest.yml` | diario `07:30` | Solo drena la cola. Respeta `users.digest_frequency` ([013](013-alert-frequencies-daily-weekly-instant-diferido.md)): **diaria** ese día; **semanal** solo **lunes UTC**. **No** hace match. |

CLI: `run-alerts --phase match|send|all`. Match → `--phase match`; digest → `--phase send --send`.

Ingestas (mismo despertador externo, diario UTC): PLACSP ×3 a 00:00 / 02:00 / 04:00 (`placsp` / `placsp_menores` / `placsp_agregadas`); Euskadi 06:00; Catalunya 06:30. Un dispatch PLACSP = **una** sindicación (tres jobs HTTP). Limpiezas: `cleanup-tenders` 17:00; `cleanup-orphans` 17:15. Detalle: [runbook](../runbooks/external-cron-dispatch.md).

### Ventana de match (sin `since_days`)

- **No** ventana por calendario (`since_days`).
- `source_sync` con `status ∈ {success, partial}` cuya `(finished_at ATUTC)::date` es el día del job (`--sync-date`, default = día UTC).
- Licitaciones cuyo `coalesce(tenders.updated_at, tenders.created_at)` cae en algún `[started_at, finished_at]` de esos syncs.
- Se usa **`updated_at` (negocio)**, no `tender_sources.last_seen_at`.

### Manual

`workflow_dispatch` desde UI o script: dry-run por defecto. Sin secrets, modos write fallan en el guard.

### Alternativas descartadas

- **Confiar en `on.schedule` de GitHub.** Descartada: best-effort; retrasos/drops sin run (observado en prod).
- **Mantener un solo cron diario match+send con `since_days`.** Descartada: confunde ritmos.
- **Ventana por `last_seen_at`.** Descartada: alertaría re-visitas sin cambio.
- **Match encadenado con `workflow_run` tras cada fuente.** Aplazado: un disparo diario tras el bloque de ingestas basta al inicio.
- **Backfill al crear/activar alerta en este ADR.** Fuera de corte → backlog.

## Consecuencias

### Positivas

- Match alineado con descarga; envío alineado con preferencia de cuenta.
- Despertador bajo control operativo (horario y reintentos del servicio externo).
- Contrato claro: dos YAML + CLI `--phase` + runbook de dispatch.

### Negativas / riesgos

- PAT / secreto del despertador **fuera del repo**; rotación y scope mínimos.
- Si se reactiva `on.schedule` **y** el cron externo, doble disparo.
- Si una ingesta se alarga más allá de 07:15, el match puede ver syncs incompletos → re-dispatch de `alerts-match`.
- Alerta creada tras el match del día no ve el catálogo hasta el próximo match (salvo backfill en backlog).

## Riesgos

| Riesgo | Mitigación |
|---|---|
| GitHub `schedule` silencioso | No usar `on.schedule` en ingest/alertas; despertador externo |
| Doble corrida | No reintroducir `schedule` mientras el cron externo esté activo |
| PAT filtrado | Fine-grained mínimo; no versionar; rotar si hay sospecha |
| Match sin syncs success ese día | `tenders_seen=0`; re-dispatch manual |
| Carrera match vs digest | Digest 07:30, match 07:15 |
| Reintroducir `since_days` en el match post-ingesta | Prohibido; legado solo para backfill futuro |

## Verificación

- Workflows ingest/alertas: solo `workflow_dispatch`; sin `on.schedule`.
- Runbook external-cron-dispatch + script `dispatch-workflow.sh`.
- Cadencia estable documentada (ingest/match/digest/limpiezas diarios UTC; ver runbook).
- `run-alerts --write --phase match` no llama Resend; no acepta `--send`.
- Ventana = sync del día + `updated_at`; sin input `since_days` en workflows.
- Enmienda en [005](005-ingesta-actions-manual-first-cron-off.md).

## Referencias

- [005](005-ingesta-actions-manual-first-cron-off.md) — historia manual-first → cron
- [012](012-digest-email-job-python-sin-edge-function.md) — envío desde Python
- [013](013-alert-frequencies-daily-weekly-instant-diferido.md) — diaria / semanal
- [docs/runbooks/external-cron-dispatch.md](../runbooks/external-cron-dispatch.md)
- `.github/workflows/alerts-match.yml` · `alerts-digest.yml` · ingest-*
- `scripts/dispatch-workflow.sh`
- `ingestion/src/efilicit_ingestion/run_alerts.py` · `alerts/postgres.py`
- `docs/plans/BACKLOG.md` — backfill al crear/activar alerta
