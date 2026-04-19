# Modo: batch - Procesamiento Masivo de Ofertas

Dos modos de uso: conductor interactivo o script standalone para URLs ya
recolectadas.

## Arquitectura

```text
Codex conductor
  -> navega portales / recoge URLs y JDs
  -> lanza workers `codex exec`
  -> guarda estado en batch-state.tsv
  -> mergea tracker-additions al final
```

Cada worker es un proceso `codex exec` con contexto limpio. El conductor solo
orquesta.

## Archivos

```text
batch/
  batch-input.tsv
  batch-state.tsv
  batch-runner.sh
  batch-prompt.md
  logs/
  tracker-additions/
```

## Modo A: Conductor interactivo

1. Lee `batch/batch-state.tsv` para saber que ya se proceso.
2. Navega el portal y extrae URLs o JDs desde el DOM.
3. Guarda cada JD en un archivo temporal.
4. Calcula el siguiente `REPORT_NUM`.
5. Ejecuta un worker `codex exec` con `batch/batch-prompt.md`.
6. Actualiza `batch-state.tsv`, guarda logs y continua con la siguiente oferta.
7. Al final, mergea `tracker-additions/` en `applications.md`.

## Modo B: Script standalone

```bash
batch/batch-runner.sh [OPTIONS]
```

Opciones:
- `--dry-run` - lista pendientes sin ejecutar
- `--retry-failed` - solo reintenta fallidas
- `--start-from N` - empieza desde ID N
- `--parallel N` - N workers en paralelo
- `--max-retries N` - intentos por oferta

Variable de entorno:
- `CAREER_OPS_AGENT_CLI=codex` por defecto
- `CAREER_OPS_AGENT_CLI=claude` para la ruta legacy

## Formato batch-state.tsv

```text
id  url  status  started_at  completed_at  report_num  score  error  retries
```

## Resumabilidad

- Si el proceso muere, re-ejecuta y usa `batch-state.tsv` para saltar completadas.
- `batch-runner.pid` evita doble ejecucion.
- Cada worker es independiente: un fallo no bloquea el resto.

## Workers

Cada worker recibe `batch-prompt.md` como prompt completo y debe producir:
1. Report `.md` en `reports/`
2. PDF en `output/`
3. Linea TSV en `batch/tracker-additions/{id}.tsv`
4. JSON final por stdout

## Gestion de errores

| Error | Recovery |
|-------|----------|
| URL inaccesible | Marca `failed` y continua |
| JD tras login | El conductor intenta leer DOM; si falla, marca `failed` |
| Cambio de layout | El conductor o el worker razonan sobre HTML actual |
| Worker cae | Marca `failed`; retry con `--retry-failed` |
| PDF falla | Se conserva el report; el PDF queda pendiente |
