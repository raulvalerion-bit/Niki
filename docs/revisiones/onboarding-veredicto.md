# VEREDICTO revisor-visual — onboarding (recorrido de inicio)
Fecha: 2026-12-13 00:00
Screenshot: docs/revisiones/repaso-2026-12-13/qa-ob-00-apertura.png
Usabilidad: 35/40
Craft: 17/20
Copy (si vende): 17/20
Fidelidad (si hubo referencia): N-A
Veredicto: NO LISTA

## Contexto de esta re-certificación (4ª pasada de esta tanda)
Pasada inmediatamente anterior: 33/40 · 16/20 · 17/20 · NO LISTA. Único cambio de código desde
entonces, en tres frentes, todos verificados línea por línea en `app/onboarding/page.tsx`:
1. **Top Defecto #1 (gate de carga cognitiva)**: `OCASIONES` bajó de 6 a 5 entradas (L99-105) —
   4 opciones núcleo (Entrevista de trabajo, Primera cita, Reunión de negocios, Salida con
   amigos) + "Otro momento" (`MoreHorizontal`). El grid `[&>*:last-child:nth-child(odd)]:col-span-2`
   (L606) hace que la 5ª opción ocupe su propia fila a ancho completo — confirmado en código y en
   las 4 capturas `ocasion5-*`: 2x2 + 1 fila completa, exactamente como se describe. Decisión
   aprobada explícitamente por el dueño del proyecto (consultado, no unilateral), documentada en
   el comentario de L92-98.
2. **Top Defecto #2 (padding del plegable)**: el párrafo del disclosure abierto ahora lleva
   `pb-[max(16px,env(safe-area-inset-bottom))]` (L651), igual que `HojaSalida` y el CTA de
   resultado. Confirmado en `ocasion5-812-abierto.png`: el texto ya no llega al borde crudo del
   viewport.
3. **Top Defecto #4 (verificación visual pendiente)**: `qa-ob-13-retomar-confirmando.png`
   RECAPTURADA — el ícono `AlertTriangle` se ve correctamente antepuesto al texto "¿Seguro?...",
   sin distorsión por el `underline` del botón (el ícono tiene `shrink-0` y no hereda el
   subrayado visualmente). Verificación cerrada: ya no es un defecto pendiente.

## Verificación de las capturas nuevas
- `ocasion5-812-cerrado.png` / `ocasion5-667-cerrado.png`: grid limpio de 4+1, sin apiñamiento.
  En 667px el grid por sí solo ya pide scroll para ver "Otro momento" completo — esperado y
  aceptable (contenido que excede el viewport sin recorte ni superposición real, solo requiere
  deslizar; distinto de "forzar scroll" cuando hay 6 opciones problemáticas).
- `ocasion5-812-abierto.png` / `ocasion5-667-abierto.png`: el plegable abre con aire antes del
  borde en ambos tamaños — el defecto de la pasada anterior (texto pegado al borde de 812px)
  ya no se observa. (El badge rojo de depuración de Next.js dev cubre parte del renglón final en
  812px — se ignora al puntuar, es un artefacto de la herramienta de captura, no del producto.)
- `ocasion5-812-tiempo-siguiente.png` / `ocasion5-667-tiempo-siguiente.png`: elegir "Otro
  momento" avanza correctamente a "tiempo" sin fricción.
- `otro-reconocimiento2.png` / `otro-resultado.png`: el label "Otro momento" se lee bien en el
  ejemplo de tono y en la fila "Enfocado en" del resumen final — sin overflow ni truncado.
- Las 12 capturas del recorrido general sin relación con "ocasión" (qa-ob-00 a qa-ob-12)
  confirman cero regresión en el resto del flujo.

## Detalle Usabilidad (0-4 cada una)
- h1 Visibilidad del estado: 4 — sin cambios, confirmado de nuevo (loading con anillo + 4 líneas
  de labor illusion, barra de progreso animada).
- h2 Lenguaje del usuario: 3 — sin cambios, 100% español, vocabulario de marca consistente.
- h3 Control y libertad: 4 — sin cambios; confirmación de 2 toques con ícono de alerta ya
  verificada visualmente esta ronda.
- h4 Consistencia: 3 — sin cambios; sigue habiendo 2 patrones de interacción para el mismo
  concepto de ayuda contextual (texto fijo en "objetivo"/"dolor" vs. plegable en "ocasión") — un
  ojo entrenado lo nota, no el usuario promedio.
- h5 Prevención de errores: 3 — sin cambios.
- h6 Reconocer vs recordar: 4 — sin cambios, re-confirmado.
- h7 Flexibilidad (código): 3 — sin cambios.
- h8 Estético y minimalista: **4 (sube de 3)** — el único motivo explícito que lo frenaba
  (el estado abierto del plegable tocando el borde del viewport) está resuelto; la pantalla de
  "ocasión" ahora es limpia en sus 2 estados, sin apiñamiento ni elementos que no se ganen su
  lugar.
- h9 Errores con solución: 3 — sin cambios.
- h10 Ayuda contextual: **4 (sube de 3)** — la ayuda de "ocasión" es legible, accesible
  (`aria-expanded`) y ahora con aire suficiente en su estado abierto; sin el residual de padding
  que la frenaba.

**Total usabilidad: 35/40** — sube 2 puntos respecto a la pasada anterior (33→35), quedando a
**1 solo punto** del gate de 36. El techo sigue siendo estructural: 5 ejes (h2, h4, h5, h7, h9)
permanecen topados en 3/4 por pulido disperso del flujo completo, sin relación con lo tocado
esta ronda — ver Top Defecto #1.

## Detalle Craft (0-4 cada eje)
- Jerarquía: 3 — sin cambios.
- Profundidad: 3 — sin cambios.
- Identidad ownable: 3 — sin cambios.
- Movimiento: 4 — sin cambios; el plegable ya evaluado en la pasada anterior sigue respetando
  `prefers-reduced-motion`.
- Encaje óptico: **4 (sube de 3)** — el residual que impedía el 4 (texto del plegable sin padding
  de zona segura) está resuelto y confirmado en captura; radios, chips y padding simétrico se
  mantienen consistentes en toda la pantalla de "ocasión" en sus 2 estados y en ambos tamaños de
  viewport probados.

**Total craft: 17/20** — cruza el gate de ≥16/20 con margen.

## Detalle Copy (0-4 cada eje) — FICHA-AVATAR.md como fuente
(Sin cambios de copy relevantes: la 5ª opción "Otro momento" y su entrada en `EJEMPLO_AJUSTE`
son contenido de respaldo genérico para un camino de escape, no copy nuevo de venta.)
- Idea única dominante: 3 — "Check de Presencia" atraviesa todo el recorrido sin desviarse,
  incluido el camino de "Otro momento".
- Especificidad y prueba: 3 — números concretos y trazables en el resto del flujo; el ejemplo de
  "Otro momento" es deliberadamente genérico (ver Top Defecto #3) sin bajar el eje porque está
  rotulado como ejemplo de tono, no como análisis real.
- Emoción/dolor real: 4 — cita casi literal los dolores #1/#2/#4 y la objeción #4 de
  FICHA-AVATAR.md.
- Claridad de oferta: 3 — sin cambios.
- Dirección a una acción: 4 — un solo tipo de CTA repetido en 1ª persona, incluido en el camino
  de "Otro momento".

**Total copy: 17/20** (ningún eje ≤2)

Sub-checks binarios: garantía nombrada con plazo — NO aparece en este tramo (esperable, vive en
paywall); message-match — no verificable sin el creativo de origen.

## Fidelidad a referencia
N/A — FICHA-ARTE.md confirma que no hubo imagen de referencia del usuario (Ruta 1, 2026-09-17).

## GATE DOBLE
Craft 17/20 ≥ 16 — CUMPLE. Usabilidad 35/40 < 36 — NO CUMPLE (por 1 punto). El gate exige ambos
umbrales simultáneamente: la pantalla sigue NO LISTA aunque los 3 defectos puntuales de la pasada
anterior quedaron resueltos y verificados.

## TOP DEFECTOS (máx 5, por impacto)

1. **[Techo estructural de usabilidad, flujo general — h2, h4, h5, h7, h9]** Con los 3 fixes de
   esta ronda cerrados, la usabilidad sube a 35/40 pero sigue 1 punto por debajo del gate de 36.
   Cinco ejes permanecen topados en 3/4 por detalles dispersos, sin una causa única: h2 (lenguaje)
   no tiene jerga pero tampoco un ojo de redacción que lo distinga; h5 (prevención) tiene poco
   margen de mejora porque casi todo el flujo es de selección (no hay inputs libres que validar);
   h7 (flexibilidad) solo ofrece navegación por teclado, sin atajos adicionales; h9 (errores) no
   tiene casos de error reales visibles en el recorrido feliz para evaluar. Fix: antes de la
   próxima certificación, dedicar una ronda de pulido específica a estos 5 ejes con cambios
   puntuales y verificables (p. ej. documentar/exponer el atajo de teclado en la UI para h7, un
   estado de error real de red/storage con mensaje accionable para h9) en vez de otro fix aislado.
2. **[Personalización perdida en "Otro momento", app/onboarding/page.tsx:104 (OCASIONES),
   L140 (EJEMPLO_AJUSTE['otro']), PantallaReconocimiento2 y PantallaResultado]** El usuario que
   elige la opción de escape recibe un ejemplo de tono y un resumen final 100% genéricos ("Otro
   momento" / "Tu estilo ya va bien encaminado..."), diluyendo para ese segmento la promesa
   central de personalización que el resto del recorrido sí cumple (confirmado en
   `otro-reconocimiento2.png` y `otro-resultado.png`). Severidad media: no rompe el flujo, pero
   un usuario que leyó "hecho con tus 4 respuestas" y ve un ejemplo que podría aplicarle a
   cualquiera nota la diferencia. Fix: al elegir "Otro momento", mostrar un campo de texto corto
   opcional ("¿Cuál?") y usarlo en el copy de reconocimiento2/resultado en vez del fallback fijo.
3. **[Consistencia del patrón de ayuda contextual, app/onboarding/page.tsx:626-663]** Siguen
   conviviendo 2 patrones para el mismo concepto: texto siempre visible en "objetivo"/"dolor" vs.
   plegable en "ocasión". Detectable solo por un ojo entrenado (h4=3, no h4=2). Fix: unificar a un
   solo patrón — el plegable es el que mejor escala si se agrega una 5ª pregunta con poco espacio.
4. **[Pregunta "ocasión" en 5 opciones, app/onboarding/page.tsx:99-105]** Severidad baja: el
   fix resuelve el problema real (6 opciones, apiñamiento) pero el conteo técnico de opciones
   (5) sigue 1 por encima del límite estricto ≤4 del gate de carga cognitiva del SO. Mitigado
   por el patrón "4 núcleo + catch-all", una convención aceptada y aprobada explícitamente por el
   dueño. No bloqueante hoy; si se necesita una 6ª opción en el futuro, preferir 2 pasos de 3 en
   vez de seguir creciendo el catch-all.

## Condición para la próxima pasada
Los 3 defectos puntuales de la pasada anterior (opciones de "ocasión", padding del plegable,
verificación del ícono de confirmación) están resueltos y verificados en código + 9 capturas
nuevas, sin regresión en las otras 12 capturas del recorrido general. Usabilidad sube de 33 a
35/40 y craft cruza su gate con margen (16→17/20). Lo único que falta para LISTA es 1 punto más
de usabilidad: atacar el Top Defecto #1 (los 5 ejes topados en 3/4) con cambios puntuales y
verificables en vez de otro fix aislado — ya no hay una regresión ni un defecto único que resolver,
es una ronda de pulido general dirigida.
