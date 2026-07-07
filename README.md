<div align="center">

# 🚀 Sistema de Marketing con Claude + Higgsfield

**Marketing completo para cualquier negocio sin saber de marketing:**
estrategia → reels a volumen → assets con IA → Meta Ads → medir y repetir.

![Claude](https://img.shields.io/badge/Claude-AI-D97757?logo=anthropic&logoColor=white)
![Higgsfield](https://img.shields.io/badge/Higgsfield-Video%20IA-8A2BE2)
![Meta Ads](https://img.shields.io/badge/Meta%20Ads-MCP%20oficial-0668E1?logo=meta&logoColor=white)
![Instagram](https://img.shields.io/badge/Instagram-Trial%20Reels-E4405F?logo=instagram&logoColor=white)
![License](https://img.shields.io/badge/Licencia-MIT-green)

</div>

---

## 💡 Qué es

Un sistema de archivos y prompts que convierte a Claude en tu equipo de marketing. Tú pones el negocio; los playbooks contienen las decisiones. Basado en sistemas reales de creadores que publican 40-160 reels/mes, actualizado a cómo funcionan Instagram y Meta Ads en 2026.

```mermaid
flowchart LR
    A[📋 Brief del negocio] --> B[🎯 Estrategia]
    B --> C[💡 30 ideas/mes]
    C --> D[✍️ Guiones en tu voz]
    D --> E[🎬 Producción<br>cámara o Higgsfield]
    E --> F[📱 Trial Reels<br>en Instagram]
    F --> G{🏆 ¿Ganador?}
    G -- Sí --> H[🔁 Republicar ×4<br>1 viral = 4 virales]
    G -- Sí --> I[💰 Meta Ads<br>Advantage+]
    G -- No --> C
    I --> J[📊 Dashboard] --> C
```

## 🤖 Skills y agentes incluidos (modo automático)

El repo trae **8 skills** y **3 agentes** para Claude. En Claude Code se cargan solos al abrir la carpeta; en Cowork se instalan los `.skill` desde Ajustes → Capacidades.

**La skill principal:** `marketing-plan` — le pasas un producto (o varios) y orquesta todo el pipeline:

> *"Hazme el plan de marketing de este producto: [URL o descripción]"*

| Skill | Hace |
|---|---|
| `marketing-plan` 🎛️ | Orquestador: producto → plan completo (investigación → estrategia → contenido → assets → ads) |
| `generador-ideas` | 30 ideas/mes desde tu estrategia + competidores |
| `guionista` | Guiones de 30-45s y copys de ads EN TU VOZ |
| `generador-trial-reels` | Variaciones para testear + republicación de ganadores (NVL1-4) |
| `planificador-contenido` | Calendario semanal ejecutable + lista de producción |
| `disenador-lead-magnets` | PDFs con marca + reel "comenta X" + DM |
| `higgsfield-producer` | 8 recetas de generación de video/imagen vía MCP |
| `meta-ads-launcher` | Campañas Advantage+ con reglas Andromeda (plantilla → lanzar → optimizar) |

| Agente | Rol |
|---|---|
| `investigador-mercado` | Competidores, ángulos, precios y hooks del nicho (con búsqueda web) |
| `estratega` | Brief + investigación → posicionamiento, cliente ideal, pilares |
| `analista-metricas` | Métricas → veredictos: matar / iterar / escalar / republicar |

## 🧩 Tutorial: cómo agregar las skills a tu Claude

### Opción A — Claude Code (automático)
No hay que instalar nada: al abrir esta carpeta, Claude Code carga solo las skills de `.claude/skills/` y los agentes de `.claude/agents/`.
¿Las quieres en todos tus proyectos? Copia las carpetas a `~/.claude/skills/` (global).

### Opción B — Cowork (app de escritorio de Claude)
1. Comprime la carpeta de una skill en `.zip` y cámbiale la extensión a `.skill`. En PowerShell (Windows):
   ```powershell
   Compress-Archive -Path .claude\skills\marketing-plan\* -DestinationPath marketing-plan.zip
   Rename-Item marketing-plan.zip marketing-plan.skill
   ```
2. Instálala por cualquiera de las dos vías:
   - **Ajustes → Capacidades → Agregar skill** y sube el archivo, o
   - arrastra el `.skill` a un chat de Cowork y pulsa el botón **"Save skill"**.
3. Repite con las skills que quieras (mínimo recomendado: `marketing-plan`, `higgsfield-producer`, `meta-ads-launcher` — el orquestador cubre el resto vía prompts).

### Opción C — claude.ai (web, planes de pago)
**Ajustes → Capacidades** → subir el `.zip` de la carpeta de la skill (con el `SKILL.md` dentro).

> **Notas:** los *agentes* (`.claude/agents/`) solo funcionan en Claude Code; en Cowork/claude.ai el orquestador hace ese trabajo en el hilo principal. Tras instalar, verifica escribiendo: *"¿qué skills tienes disponibles?"* — deben aparecer en la lista.

## 📂 Estructura

| Carpeta | Contenido |
|---|---|
| `.claude/` | **Skills y agentes** (el modo automático) |
| `00-brief/` | Plantilla para definir cualquier negocio en 10 preguntas |
| `01-estrategia/` | Playbook de posicionamiento, cliente ideal y pilares |
| `02-contenido/` | Sistema de reels: Trial Reels, "1 viral = 4 virales", repurposing 1→20, calendario |
| `03-higgsfield/` | Playbook + 8 recetas para generar videos/anuncios con IA desde Claude |
| `04-meta-ads/` | Playbook para la era Andromeda + conexión MCP oficial + plantilla de campaña |
| `05-prompts/` | Versión manual de las skills (para claude.ai sin soporte de skills) |
| `06-metricas/` | Dashboard con reglas de decisión (matar / iterar / escalar) |
| `HOW_TO_USE.md` | **👉 Empieza aquí** — guía paso a paso |
| `RECURSOS.md` | Conectores, skills de GitHub y fuentes de la investigación |

## ⚡ Quick start

### Con las skills ya instaladas (o en Claude Code)
Una sola frase dispara todo el pipeline:

> **"Hazme el plan de marketing de este producto: [URL / foto / descripción]"**

*(En Claude Code no instalas nada: las skills se cargan solas al abrir la carpeta.)*

### Arranque universal — valida e instala durante el proceso
¿No sabes si las skills están instaladas? Abre la carpeta del repo en Claude y pega esto tal cual:

```text
Arranca el sistema de marketing de esta carpeta:
1. Verifica cuáles de estas skills tienes disponibles: marketing-plan,
   higgsfield-producer, meta-ads-launcher, generador-ideas, guionista,
   generador-trial-reels, planificador-contenido, disenador-lead-magnets.
2. Las que falten: léelas de .claude/skills/[nombre]/SKILL.md y aplícalas
   igual desde el archivo. Si estamos en Cowork, empaquétalas como .skill
   y preséntamelas para instalarlas con el botón "Save skill".
3. Verifica los conectores: Higgsfield (MCP) y Meta Ads oficial
   (https://mcp.facebook.com/ads). Dime cuál falta y cómo conectarlo.
4. Cuando todo esté listo, pídeme el producto y ejecuta marketing-plan.
```

Claude valida lo que hay, resuelve lo que falta y arranca — las skills funcionan aunque no estén instaladas porque viven como archivos dentro del repo.

### Setup mínimo previo
1. **Clona** el repo y ábrelo en Claude (Cowork o Claude Code).
2. **Conecta** Higgsfield (MCP) y Meta Ads (`https://mcp.facebook.com/ads` como conector personalizado) — el arranque universal te guía si faltan.

Todo lo demás está en [`HOW_TO_USE.md`](HOW_TO_USE.md).

## 📋 Requisitos

**Obligatorio (solo esto):**
- Claude (Cowork / Claude Code / claude.ai con conectores)
- Cuenta de Instagram en modo profesional (gratis, se activa en Ajustes → Tipo de cuenta)

**Opcional (se agrega cuando toque):**
- Cuenta de [Higgsfield](https://higgsfield.ai/pricing) (desde $15/mes) — solo si no quieres grabar tú
- Trial Reels — se desbloquean solos al llegar a 1,000 seguidores; **no los necesitas para empezar**
- Cuenta publicitaria en [Meta Business](https://business.facebook.com) — solo al encender ads (semana 3-6+)

## 🌱 ¿Vas empezando de cero (0 seguidores)?

El sistema funciona igual desde el día 1 — solo cambia cómo publicas:

| Etapa | Qué cambia |
|---|---|
| **0 → 1,000 seguidores** | Publica todo como reel **normal** (sin trials). Mismo volumen, mismas ideas, mismos guiones. Espacia las variaciones de un mismo contenido 48h+ para no verte repetitivo. |
| **1,000+ seguidores** | Se desbloquean los Trial Reels → activa el modo trial del calendario (60-70% pruebas). |
| **2-3 reels ganadores** | Recién aquí considera Meta Ads — nunca antes de validar contenido gratis. |

De cero, tu única meta las primeras semanas: **publicar 1-2 reels diarios sin fallar**. El algoritmo de Instagram muestra los reels de cuentas nuevas a no-seguidores por defecto, así que cada publicación ya es una prueba.

## ⚠️ Disclaimer

Este repo contiene plantillas y estrategias, no garantías de resultados. Verifica precios y features de terceros (cambian rápido). No incluye datos de negocios reales: los archivos generados por el sistema quedan excluidos del repo vía `.gitignore`.

## 📄 Licencia

[MIT](LICENSE) — úsalo, modifícalo y compártelo libremente.
