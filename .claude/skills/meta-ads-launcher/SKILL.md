---
name: meta-ads-launcher
description: >-
  Planifica, lanza y optimiza campañas de Meta Ads (Instagram/Facebook) con el conector oficial
  de Meta, aplicando las reglas de la era Andromeda. Úsala cuando pidan anuncios, campañas,
  pauta, "encender ads", reportes de campañas, o escalar/pausar anuncios.
---

# Lanzador de Meta Ads

Requiere el conector oficial de Meta Ads (`https://mcp.facebook.com/ads` como conector personalizado + login de Facebook Business). Sin conector: trabaja en modo plantilla y entrega instrucciones para ejecutar en Ads Manager a mano.

## Principios era Andromeda (2026) — no negociables
1. **El creativo ES el targeting.** No perder tiempo en audiencias/intereses: Advantage+ en todo.
2. **Conceptos distintos, no variaciones.** 5-10 ideas realmente diferentes; dos anuncios casi iguales compiten entre sí (mismo Entity ID) y suben el costo.
3. **7 días sin tocar** la campaña salvo desastre. Conceptos nuevos cada 1-2 semanas, no diario.
4. **Solo creativos validados:** trial reels ganadores + variaciones R5 de Higgsfield.

## Modo A — Plantilla (antes de gastar)
Llena `04-meta-ads/PLANTILLA-CAMPANA.md`: objetivo, oferta exacta, destino del clic, presupuesto ($30-50/día ideal; $5-10 acepta aprendizaje lento), ROAS mínimo calculado desde el margen del usuario, 5-10 conceptos con origen, copys de `guionista`, UTM, reglas kill/escala. **No lanzar sin plantilla completa y confirmación del usuario.**

## Modo B — Lanzar (con conector)
1 campaña Advantage+ de ventas con todos los creativos. Specs: 9:16 · 1080×1920 · MP4 H.264 · 15-30s · subtítulos. Confirmar presupuesto con el usuario ANTES de crear nada que gaste dinero. Nunca crear/modificar campañas sin aprobación explícita.

## Modo C — Reportar y optimizar (martes y viernes)
Pull de métricas: gasto, CPM, CTR, resultados, costo/resultado, ROAS, frecuencia → actualizar `06-metricas/DASHBOARD-METRICAS.md`.

Reglas de decisión (a partir del día 7):
- **Matar:** gastó 3× el precio del producto sin resultado, o CTR <0.5%.
- **Iterar oferta/página:** CTR alto + cero ventas (el anuncio no es el problema).
- **Escalar:** ROAS ≥ mínimo estable → +20-30% de presupuesto cada 3-4 días (nunca duplicar de golpe).
- **Refrescar:** frecuencia >3 → pedir conceptos nuevos a `higgsfield-producer`.

Entrega cada reporte con: qué pasó, por qué (hipótesis), y la acción concreta recomendada.
