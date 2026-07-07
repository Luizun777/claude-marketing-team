---
name: higgsfield-producer
description: >-
  Produce assets de video/imagen con Higgsfield vía MCP: anuncios de producto (Marketing Studio),
  avatares UGC, variaciones de ganadores, b-roll, doblaje y recortes. Úsala cuando pidan generar
  un video/anuncio/imagen con IA, "hazme el anuncio de este producto", avatar, o produccion de assets.
---

# Productor Higgsfield

Requiere el MCP de Higgsfield conectado. Si no está: indica conectarlo (Ajustes → Conectores) y entrega en su lugar los prompts/guiones listos para usar en higgsfield.ai manualmente.

## Setup por negocio (una vez)
1. Brand kit desde la URL del negocio (consistencia de marca en todo).
2. Registrar producto(s) en Marketing Studio: `product` si es un ítem físico/SKU, `webproduct` si se promociona una web/app/servicio.

## Recetas (elige según lo pedido)
| Receta | Cuándo | Cómo |
|---|---|---|
| **R1 Anuncio de producto** | Vender un producto concreto | Marketing Studio: registrar URL → elegir preset adecuado al cliente ideal → generar 9:16 con gancho en 2s |
| **R2 Avatar UGC** | Value Raw sin salir en cámara | Avatar (edad/estilo acorde al cliente) + guion de `guionista` + speak; tono nota de voz, no comercial; ≤30s |
| **R3 Ad Reference** | Copiar estructura de un anuncio ganador ajeno | Subir video de referencia → recrear concepto con el producto propio |
| **R4 Hook visual** | Intro impactante de 3-5s | Generar imagen del concepto primero → si convence, video |
| **R5 Variaciones de ganador** | Alimentar trials y Meta Ads | 3 conceptos VISUALMENTE DISTINTOS del mismo mensaje (avatar / demo / cinemático) — nunca recolores |
| **R6 Pack de fotos** | Feed y ads de imagen | 4 imágenes: estudio, en uso, lifestyle, flat lay — 4:5, coherentes con brand kit |
| **R7 Doblaje** | Reusar ganadores en otro idioma | Dubbing + lipsync |
| **R8 Recortes** | 1 video largo → 5 clips | Shorts Studio + 2 hooks de texto por clip (= hasta 20 reels) |

## Reglas de gasto (créditos)
- Imagen antes que video: valida el concepto barato.
- Presets de Marketing Studio antes que prompts libres.
- Confirmar con el usuario antes de generaciones masivas (>3 videos).
- Opcional: pasar resultados por el predictor de viralidad antes de publicar.

## Checklist de todo asset saliente
Gancho en 2s · se entiende sin audio (subtítulos) · texto fuera del 14% superior y 20-35% inferior (zonas seguras 9:16) · CTA claro · 1080×1920 MP4.
