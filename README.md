# revision-predespliegue

Skill de Claude Code para revisar la seguridad y la resistencia de una web, API o app **propia** antes de publicarla, y vigilarla después.

Revisa 30 controles (claves expuestas, acceso a datos ajenos, Supabase/RLS, sesiones, inyección, límites de uso, HTTPS, dependencias, webhooks, copias de seguridad y otros), prueba escenarios adversos en local o staging y entrega un informe con prioridades, veredicto y correcciones.

## Instalación

Clona el repositorio en la carpeta de skills de Claude Code:

```bash
git clone https://github.com/Cardan29xd/revision-predespliegue.git ~/.claude/skills/revision-predespliegue
```

Requiere Python 3.9 o posterior. No hay que instalar paquetes.

## Uso

Abre Claude Code en la carpeta de tu proyecto y pide, por ejemplo:

- «Revisa mi app antes de publicar»
- «Ya corregí, vuelve a revisar»
- «Vigila mi web»

## Límites de seguridad

- Solo para sistemas propios o con autorización. Los scripts exigen un `alcance.json` confirmado y rechazan cualquier otra dirección.
- La web publicada solo se observa. Los ataques de prueba y la carga van contra una copia local o de staging con datos ficticios.
- Claude propone las correcciones; no cambia nada sin aprobación.

## Contenido

| Carpeta | Qué hay |
|---|---|
| `SKILL.md` | Las fases de la revisión y las reglas |
| `references/` | Guías por control y por tecnología |
| `scripts/` | Búsqueda de claves, sondeo, casos con dos usuarios, carga, informe y vigilancia |
| `assets/` | Archivos de ejemplo para configurar una revisión |
| `evals/` | Tiendas de ejemplo para evaluar la skill |

Las tiendas de `evals/` tienen **fallos a propósito** y claves inventadas. No las publiques ni las uses como base de una app.

## Qué falta por comprobar

No se ha probado con un proyecto real de Supabase, con una web publicada ni en tareas de Claude en la nube. Una revisión reduce el riesgo, pero no garantiza que no queden vulnerabilidades.
