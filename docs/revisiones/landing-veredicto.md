# VEREDICTO revisor-visual — landing
Fecha: 2026-10-17 00:00
Screenshot: docs/revisiones/repaso-2026-10-17c/landing-375.png
Usabilidad: 36/40
Craft: 16/20
Copy (si vende): 19/20
Fidelidad (si hubo referencia): N-A
Veredicto: LISTA
Detalle usabilidad: h1:4 h2:4 h3:3 h4:4 h5:3 h6:4 h7:3 h8:4 h9:3 h10:4
Detalle craft: jerarquia:3 profundidad:3 identidad:4 movimiento:3 encaje:3
Detalle copy: idea:4 especificidad:3 emocion:4 oferta:4 accion:4
Top defectos:
1. [Hero, social proof — app/page.tsx L41 — y recap, CtaFinal L224] "Prueba VIP gratis de 3 días" no aclara que la prueba gratis es EXCLUSIVA del plan Anual (components/landing/Oferta.tsx: `trialEnMensual={false}`, el Mensual muestra "Se cobra hoy, sin prueba gratis") — quien lee solo el Hero puede asumir que cualquier plan incluye prueba gratis y sorprenderse en la Oferta → fix: "Prueba gratis de 3 días en el plan Anual" (o similar) en el Hero y en el recap del CTA final. No bloqueante — el badge visible en la card Anual sí aclara la diferencia en el momento de decisión — pero vale afinarlo.
2. [Carrusel "Así se ve tu Check de Presencia", frame 3 — public/capturas/resultado-ejes.webp] El frame está etiquetado "Outfit, postura y actitud, explicados" pero la captura real muestra la pantalla de Progreso/Ruta de Presencia (nivel 11/30, historial mensual) en vez de la explicación inmediata de los 3 ejes tras un Check — desajuste leve entre lo prometido por el label y lo que se ve → fix: usar una captura de la pantalla de resultado inmediato con los 3 ejes explicados, o ajustar el label al contenido real mostrado.
3. [public/capturas/ocasion.webp, frame 1 del carrusel] La foto en el selector sigue siendo una silueta gris genérica con borde punteado — a primera vista puede leerse como "falta foto" más que "foto ya puesta", aunque "Cita" sí aparece elegida. Nota: decisión deliberada del dueño del proyecto (2026-10-17, "usa una genérica" en vez de esperar foto real/stock) — no es motivo de bloqueo, solo oportunidad de pulido cuando haya una foto real disponible.
4. [Sistema de profundidad, toda la página] Solo 2 de los 3 niveles canónicos de profundidad están presentes de forma consistente (base + elevado vía SectionShell); no hay un tratamiento "hundido" en ningún bloque secundario → fix opcional: dar un tratamiento ligeramente hundido a algún bloque de apoyo (p.ej. "Antes"/"Hoy" en gris) para completar el sistema de 3 niveles y subir el eje de profundidad.
5. [components/landing/Hero.tsx L77 y FooterLegal.tsx L46/L59] El color `--text-tertiary` (#8a6448) usado en "Entrar", enlaces del footer y copyright mide ~4.64:1 sobre `--bg` (#fdefdc) — pasa AA (≥4.5:1) pero por un margen mínimo; cualquier ajuste futuro de alguno de los dos tokens podría romperlo sin que nadie lo note a simple vista → recomendación: fijar este par en un test de regresión de contraste o oscurecer ligeramente el tono para dejar margen de seguridad.

Verificado contra el veredicto anterior (2026-10-17, repaso-2026-10-17b, NO LISTA 33/40·16/20·copy 19/20):
(1) components/landing/Solucion.tsx L108-120 — la clase `opacity-70` fue retirada del `<p>` del label "DESPUÉS" (y del label "ANTES"); ambos labels usan ahora `text-[var(--gold-text)]`/`text-[var(--text-tertiary)]` al 100% de opacidad. Calculado manualmente (WCAG): `--gold-text` #3c2412 sobre `--gold` #d4a72c ronda ~6.4:1 — pasa AA con margen amplio. Confirmado leyendo el código, no solo la captura.
(2) app/page.tsx L146-178 — `anual.nombre` ahora es `'VIP Pro Anual'` y `mensual.nombre` es `'VIP Pro Mensual'`, coincidiendo con `PLANES.anual.nombre`/`PLANES.mensual.nombre` en app/paywall/page.tsx L42-57. "VIP" ahora aparece de forma consistente en Hero (L41), Oferta (cards) y CtaFinal (L224) — confirmado leyendo ambos archivos.
(3) La captura nueva (repaso-2026-10-17c, cookies ya aceptadas) no muestra ninguna franja superpuesta sobre el visual del teléfono del Hero; el componente AvisoCookies.tsx solo se monta cuando `decision === null`, por lo que con la decisión ya guardada el aviso no se renderiza — confirmado en código y en la captura.
(4) La silueta genérica en ocasion.webp sigue presente — ya no se cuenta como defecto nuevo ni bloqueante, por indicación explícita de que es decisión deliberada del dueño (nota #3 arriba, degradada a pulido opcional).

Gate de carga cognitiva: 0 fallas (listas ≤5 ítems, 1 acción primaria repetida en todos los CTA, nada que pedir memorizar — la Oferta es autocontenida con sus propios badges de trial, bloques de texto cortos, próximo paso siempre obvio).
Revisión completa de cero (los 10 componentes de components/landing/ leídos íntegros: Hero, Problema, Agitacion, Solucion, AppPorDentro, Oferta, Garantia, Faq, CtaFinal, FooterLegal, ui.tsx, MarkedCopy.tsx) más app/page.tsx, app/paywall/page.tsx (para la trazabilidad del nombre de plan), FICHA-ARTE.md y FICHA-AVATAR.md — no se encontraron defectos NUEVOS que bloqueen el gate. Con ambos defectos concretos del veredicto anterior confirmados corregidos en código (no solo en la captura) y sin regresiones, usabilidad cruza el umbral de 36/40; craft (16/20) y copy (19/20) ya lo cruzaban. GATE DOBLE cumplido (≥36/40 usabilidad Y ≥16/20 craft) y copy ≥16/20 sin ningún eje ≤2 (mínimo eje: especificidad=3).

## Re-confirmación 2026-12-13 — sin re-render, código de la pantalla sin cambios
El gate automático de cierre marcó este veredicto como caducado porque hay .tsx más nuevos en el
repo (app/login/page.tsx, app/app/progreso/page.tsx, components/app/HoyInicio.tsx,
app/onboarding/page.tsx) — ninguno es la landing. Verificado por fecha de archivo: app/page.tsx y
los 10 componentes de components/landing/ (Hero, Problema, Agitacion, Solucion, AppPorDentro,
Oferta, Garantia, Faq, CtaFinal, FooterLegal, ui.tsx, MarkedCopy.tsx) tienen mtime anterior al de
este veredicto (2026-10-17 17:30) — ninguno se tocó desde la certificación. Veredicto LISTA
36/40·16/20·19/20 sigue vigente sin cambios; esta nota solo re-sella la fecha para el gate
automático (detalle de la verificación en ESTADO.md → Problemas conocidos → veredicto:landing).

## Re-sello 2026-12-13 (segunda vez, misma sesión) — sin cambios de código
Se siguió trabajando en app/onboarding/page.tsx (pantalla distinta) después del re-sello
anterior, lo que volvió a disparar el gate de "código más nuevo". components/landing/ y
app/page.tsx siguen sin tocarse desde la certificación original. Mismo veredicto LISTA
36/40·16/20·19/20, solo se re-sella la fecha de nuevo.