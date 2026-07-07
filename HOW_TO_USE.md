# HOW TO USE — Sistema de Marketing con Claude + Higgsfield

Sistema para hacer el marketing de **cualquier negocio o proyecto**: estrategia → reels a volumen (Trial Reels) → assets con Higgsfield → anuncios en Meta Ads → medir y repetir. No necesitas saber marketing: los playbooks contienen las decisiones y tú solo sigues el flujo con Claude.

## Setup (una sola vez, ~15 min)
1. **Higgsfield** — ✅ ya conectado a Claude. Solo necesitas cuenta con créditos ([plan Plus $39/mes recomendado](https://higgsfield.ai/pricing); empieza con Starter $15 si dudas).
2. **Meta Ads** — Ajustes → Conectores → *Agregar conector personalizado* → `https://mcp.facebook.com/ads` → inicia sesión con Facebook. Antes: cuenta en business.facebook.com + Instagram vinculado a una página.
3. **Instagram** — cuenta profesional (gratis). **¿Empiezas de cero?** El sistema funciona igual: publica todo como reel normal con el mismo volumen; los Trial Reels son opcionales y se desbloquean solos a los 1,000 seguidores. Meta: 1-2 reels diarios sin fallar.

## ⚡ Modo automático (recomendado)
Con las skills instaladas (`.claude/skills/` — en Claude Code se cargan solas; en Cowork instala los `.skill` en Ajustes → Capacidades), todo el flujo de abajo se dispara con una frase:

> **"Hazme el plan de marketing de este producto: [URL / foto / descripción]"**

La skill `marketing-plan` orquesta: investigación (agente `investigador-mercado`) → estrategia (agente `estratega`) → 30 ideas → guiones → calendario → assets Higgsfield → borrador de campaña Meta Ads → entrega `plan-de-marketing-[producto].md`. Acepta varios productos a la vez. Cada viernes, el agente `analista-metricas` decide qué matar, iterar o escalar.

El flujo manual de abajo existe como respaldo y para entender qué hace el sistema.

## Flujo por cada negocio nuevo (semana 1)
| Paso | Qué haces | Archivo |
|---|---|---|
| 1 | Copia y llena el brief (o dile a Claude "entrevístame para llenarlo") | `00-brief/BRIEF-NEGOCIO.md` |
| 2 | "Genera mi estrategia con el playbook 1 y mi brief" | `01-estrategia/` |
| 3 | "Dame 30 ideas del mes" (Skill 1) | `05-prompts/01` |
| 4 | "Escribe los guiones de la semana" (Skill 2 — antes clona tu estilo) | `05-prompts/02` |
| 5 | "Llena mi calendario semanal" (Skill 4) | `05-prompts/04` |
| 6 | Produce los assets: graba tú, o "usa la receta R1/R2 de Higgsfield" | `03-higgsfield/RECETAS` |
| 7 | Publica según calendario (mayoría como **Trial**) y programa en Meta Business Suite | `02-contenido/` |

## Ciclo semanal permanente (2-4 h/semana)
- **Lunes:** ideas nuevas + guiones (Skills 1-2 según haga falta).
- **Martes:** producir — grabar 30-60 min o generar con Higgsfield (recetas R1-R8).
- **Miércoles:** variaciones de trial reels (Skill 3) para lo publicado.
- **Viernes:** métricas al dashboard → veredictos → programar semana siguiente (Skill 4).
- **Regla de oro:** cada ganador 🏆 se republica 4-5 veces con cambios ("1 viral = 4 virales") y se convierte en anuncio.

## Cuándo encender Meta Ads
Cuando tengas **2-3 reels ganadores validados gratis** con trials (típicamente semana 3-6):
1. "Llena la plantilla de campaña" (`04-meta-ads/PLANTILLA-CAMPANA.md`).
2. "Genera 3 variaciones del ganador con Higgsfield" (receta R5) → 5-10 conceptos distintos.
3. "Crea la campaña Advantage+ con el conector de Meta" → no tocar 7 días → decidir con las reglas del dashboard.

## Frases que puedes decirme tal cual
- "Nuevo negocio: [descripción]. Arranca el sistema desde el brief."
- "Genera el anuncio de este producto: [URL]" (Higgsfield lo hace en minutos).
- "¿Cómo van mis campañas? Actualiza el dashboard y dime qué matar y qué escalar."
- "Convierte este video largo en 20 reels" (receta R8 + Skill 3).
- "Crea el lead magnet y el reel para regalarlo" (Skill 5).
- "Prográmame el reporte de métricas todos los viernes a las 9."

## Mapa del proyecto
```
.claude/           → skills (8) y agentes (3): el modo automático
00-brief/          → quién es el negocio (empieza aquí siempre)
01-estrategia/     → posicionamiento, cliente, pilares
02-contenido/      → playbook de reels/trials + calendario + guiones e ideas
03-higgsfield/     → playbook + 8 recetas de generación de video/imagen
04-meta-ads/       → playbook de anuncios + plantilla de campaña
05-prompts/        → las 5 "skills" del sistema (ideas, guiones, trials, calendario, lead magnets)
06-metricas/       → dashboard y reglas de decisión
07-lead-magnets/   → los PDFs/documentos que regalas (los crea el Skill 5)
RECURSOS.md        → conectores, skills instaladas, repos de GitHub, fuentes
```

## Los 3 errores que el sistema evita (no los reintroduzcas)
1. **Publicar poco y "perfecto"** → gana el volumen testeado con trials, no la perfección.
2. **Variaciones cosméticas en ads** → Meta las trata como un solo anuncio; siempre conceptos distintos.
3. **Tocar campañas a diario** → decisiones solo con 7 días de data y reglas escritas.
