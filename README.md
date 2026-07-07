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

1. **Clona** el repo y abre la carpeta en Claude (Cowork o Claude Code).
2. **Conecta** Higgsfield (MCP) y Meta Ads (`https://mcp.facebook.com/ads` como conector personalizado).
3. **Dile a Claude:** `"Nuevo negocio: [descripción]. Arranca el sistema desde el brief."`

Todo lo demás está en [`HOW_TO_USE.md`](HOW_TO_USE.md).

## 📋 Requisitos

- Claude (Cowork / Claude Code / claude.ai con conectores)
- Cuenta de [Higgsfield](https://higgsfield.ai/pricing) (desde $15/mes) — opcional si grabas tú
- Instagram profesional (Trial Reels requiere 1,000+ seguidores)
- Cuenta publicitaria en [Meta Business](https://business.facebook.com) — solo al encender ads

## ⚠️ Disclaimer

Este repo contiene plantillas y estrategias, no garantías de resultados. Verifica precios y features de terceros (cambian rápido). No incluye datos de negocios reales: los archivos generados por el sistema quedan excluidos del repo vía `.gitignore`.

## 📄 Licencia

[MIT](LICENSE) — úsalo, modifícalo y compártelo libremente.
