# Playbook 4 — Meta Ads (Instagram/Facebook) + Claude

## Conexión oficial (lo del video "Meta ADs conexión oficial")
Meta lanzó su conector oficial (abril 2026): **29 herramientas** para que Claude gestione tus campañas — reportes, creación de campañas, diagnóstico — sin tokens de desarrollador y sin riesgo de baneo.

**Cómo conectarlo (una sola vez):**
1. Claude → **Ajustes → Conectores → Agregar conector personalizado**.
2. URL: `https://mcp.facebook.com/ads`
3. Inicia sesión con tu cuenta de Facebook/Business y autoriza.

Requisito previo: tener cuenta publicitaria en [business.facebook.com](https://business.facebook.com) con método de pago, y tu Instagram vinculado a una página de Facebook.

## Cómo funciona Meta Ads hoy (era "Andromeda", 2026)
Meta cambió el juego: **el creativo ES el targeting**. Ya no se gana eligiendo audiencias e intereses; el algoritmo decide a quién mostrar cada anuncio según el contenido del video.

Reglas que salen de esto:
1. **Testea CONCEPTOS distintos, no variaciones.** 5-10 ideas realmente diferentes > 50 recolores. Si dos anuncios son casi iguales, Meta los trata como uno solo (mismo "Entity ID") y compiten entre sí subiendo tu costo.
2. **No toques nada antes de 7 días** (salvo desastre evidente). El algoritmo necesita aprender.
3. **Conceptos nuevos cada 1-2 semanas**, no anuncios nuevos cada día.
4. **Advantage+ en todo** (campañas automáticas): dale libertad al algoritmo, tu trabajo es alimentarlo de buenos creativos.

## Estructura recomendada para empezar
| | Campaña |
|---|---|
| 1 | **Ventas Advantage+** — tu oferta principal, 5-10 creativos (los ganadores orgánicos + Higgsfield) |
| 2 | *(opcional al crecer)* **Testing** — conceptos nuevos; lo que gana pasa a la campaña 1 |

- **Presupuesto:** ideal $30-50/día por campaña. ¿Menos? Empieza con $5-10/día asumiendo aprendizaje más lento — sirve para validar creativos, no para escalar.
- **Ubicaciones:** automáticas (Advantage+). El 9:16 cubre Reels + Stories con un solo asset.

## Specs del asset (Reels Ads 2026)
9:16 · 1080×1920 (o 1440×2560) · MP4 H.264 · **15-30s ideal** (máx 90s) · subtítulos siempre · **zonas seguras:** nada importante en el 14% superior ni el 20-35% inferior, 6% por lado.

## El ciclo orgánico → ads (así se junta todo el sistema)
1. Los **Trial Reels ganadores** (playbook 2) ya demostraron gancho y retención gratis.
2. Higgsfield genera 2-3 **conceptos hermanos** de cada ganador (receta R5).
3. Subes ganador + variaciones como anuncios → presupuesto solo a lo ya validado.

## Frases para usar con Claude (con el conector activo)
- "Dame el reporte de mis campañas de los últimos 7 días: gasto, CPM, CTR, compras, ROAS."
- "Crea una campaña Advantage+ de ventas con objetivo compras, presupuesto $X/día, estos videos [rutas] y este copy [plantilla]."
- "¿Qué anuncios tienen CTR bajo y frecuencia alta? Propón qué pausar y qué escalar."
- "Compara el rendimiento por creativo y dime qué concepto gana para pedirle variaciones a Higgsfield."

## Reglas de decisión (revisa 2 veces/semana, decide a los 7 días)
- **Matar:** sin compras tras gastar 3× el precio del producto, o CTR < 0.5%.
- **Iterar:** CTR alto pero sin ventas → el problema es la oferta o la página, no el anuncio.
- **Escalar:** ROAS estable ≥ tu mínimo → sube presupuesto +20-30% cada 3-4 días (nunca duplicar de golpe).
