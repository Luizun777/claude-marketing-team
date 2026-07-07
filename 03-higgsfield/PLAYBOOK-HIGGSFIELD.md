# Playbook 3 — Higgsfield + Claude (producción de video/imagen con IA)

**Qué es:** Higgsfield agrupa 15+ modelos de video IA (Kling, Veo, etc.) + herramientas propias (Soul para imagen cinematográfica, Soul ID para personajes consistentes, LipSync, voces) bajo una suscripción. **Ya está conectado a este Claude vía MCP** — se genera todo desde el chat, sin abrir la web.

**Para qué lo usamos:** producir reels y anuncios sin cámara, sin actores y sin editor: anuncios de producto, avatares UGC que hablan, b-roll, variaciones de ganadores.

## Planes (facturación anual, verificado jul-2026)
| Plan | Precio/mes | Créditos | Para quién |
|---|---|---|---|
| Starter | $15 | 200 | Probar (~33 videos Kling) |
| Plus | $39 | 1,000 | **Recomendado para este sistema** |
| Ultra | $99 | 3,000+ | Volumen agencia |

Créditos extra ≈ $5/100 (ojo: expiran a los 90 días).

## Capacidades disponibles desde Claude (MCP)
| Herramienta | Qué hace | Uso en marketing |
|---|---|---|
| **Marketing Studio (DTC Ads)** | Le das la URL de tu producto/web → crea anuncios con presets probados | La vía #1 para anuncios |
| **Brand Kit** | Extrae logo, colores y tono desde tu web | Consistencia en todos los assets |
| **Avatares + Speak** | Persona IA que dice tu guion a cámara | Value Raw / UGC sin salir en cámara |
| **Ad Reference** | Le subes un anuncio que te gusta → recrea el concepto con TU producto | Copiar estructura de ganadores del sector |
| **Generar imagen/video** | Texto → imagen o video (elige modelo automáticamente) | B-roll, hooks visuales, fotos de producto |
| **LipSync / Dubbing** | Sincroniza labios / traduce videos | Reusar contenido en otros idiomas |
| **Predictor de viralidad** | Analiza un video y estima engagement/retención | Filtrar antes de publicar |
| **Shorts Studio** | Corta un video largo en clips verticales | El paso "1 video → 5 recortes" del playbook 2 |

## Flujo estándar (pídelo así en el chat)
1. **Setup una vez por negocio:** "Crea el brand kit de mi negocio desde [URL]" y "Registra mi producto desde [URL] en Marketing Studio".
2. **Generar:** "Muéstrame los presets de Marketing Studio y crea un anuncio de mi producto con el preset [X], en español, 9:16".
3. **Variar (clave para Meta Ads):** "Genera 3 conceptos visualmente DISTINTOS del mismo anuncio" — conceptos distintos, no recolores (ver playbook 4).
4. **Validar:** "Pasa el video por el predictor de viralidad".
5. **Guardar:** "Descarga el resultado en 02-contenido/assets/".

## Reglas de ahorro de créditos
- Primero genera **imagen** del concepto; si convence, pasa a video.
- Usa presets de Marketing Studio antes que prompts libres (menos intentos fallidos).
- Los videos ganadores se regeneran con variaciones — nunca partir de cero.
