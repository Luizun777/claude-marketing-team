---
name: generador-ideas
description: >-
  Genera 30 ideas mensuales de reels para Instagram a partir de la estrategia del negocio
  y el análisis de competidores. Úsala cuando el usuario pida ideas de contenido,
  "qué publico este mes", temas para reels, o cuando el orquestador marketing-plan la invoque.
---

# Generador de ideas (skill 1 del sistema)

## Insumos
Lee la estrategia del negocio (`01-estrategia/estrategia-*.md`): pilares y cliente ideal. Si no existe, pide el negocio y 3 temas que domina.

## Proceso
1. Investiga con búsqueda web qué formatos y ganchos funcionan HOY en el nicho.
2. Si el usuario dio @cuentas de competidores, analiza qué repiten (lo que se repite es lo que funciona).
3. Genera 30 ideas: 60% patrones probados del nicho con giro propio, 40% apuestas nuevas.

## Formato de salida (tabla)
| # | Pilar | Formato | Idea (1 frase) | Hook sugerido | Por qué puede funcionar |

- **Formatos:** Value Raw (consejo a cámara) · Caso de éxito (resultado real) · Insight (dato/opinión contraintuitiva).
- **Hooks:** máx 8 palabras, curiosidad o tensión real, específicos del negocio (nada genérico tipo "5 tips para...").

## Salida
Guarda en `02-contenido/ideas-[mes].md` y pide al usuario marcar 20-25 aprobadas → pasan a `guionista` y `planificador-contenido`.
