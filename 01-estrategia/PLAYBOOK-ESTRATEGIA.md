# Playbook 1 — Estrategia

**Objetivo:** convertir el brief en una estrategia clara antes de crear contenido. Sin esto, todo lo demás es ruido.

## Qué produce este paso
1. **Posicionamiento** — 1 frase: "Ayudo a [cliente] a [resultado] mediante [método], a diferencia de [alternativa]".
2. **Cliente ideal (ICP)** — dolores, deseos, objeciones, dónde pasa el tiempo.
3. **Oferta** — qué se vende, precio, garantía, urgencia.
4. **3-5 pilares de contenido** — los temas que se repetirán en todos los reels y anuncios.
5. **Análisis de competidores** — qué formatos/ganchos les funcionan (para inspirarse, no copiar).

## Prompt maestro (pégalo en Claude junto con tu brief)

```
Actúa como estratega de marketing. Lee mi brief adjunto (BRIEF-NEGOCIO).
Si falta información crítica, hazme máximo 5 preguntas antes de continuar.

Entrega:
1. Posicionamiento en 1 frase.
2. Perfil del cliente ideal: 5 dolores, 5 deseos, 5 objeciones de compra.
3. Oferta principal y 1 oferta de entrada (gratis o barata) para captar leads.
4. 4 pilares de contenido con 3 ejemplos de tema cada uno.
5. Analiza estos competidores [pega @cuentas]: qué formatos usan,
   qué ganchos repiten, qué hueco dejan libre que podemos ocupar.

Guarda el resultado en 01-estrategia/estrategia-[nombre-negocio].md
```

## Con las skills instaladas (plugin marketing)
- Pide: **"usa competitive-brief para analizar a [competidores]"** → comparativa de posicionamiento y huecos.
- Pide: **"usa campaign-plan para convertir esta estrategia en un plan de campaña de 4 semanas"**.

## Regla
Revisa la estrategia una vez al mes. Si los datos del dashboard (carpeta 06) contradicen la estrategia, ajusta la estrategia — no insistas.
