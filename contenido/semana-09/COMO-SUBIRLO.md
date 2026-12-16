# Cómo subir el contenido de la semana 9

## Qué cambia esta semana

Después de 8 semanas con el mismo gancho de apertura y el mismo CTA de cierre en todas las
piezas, esta semana se empieza a ROTAR: cada pieza abre con una de 2-3 variantes de gancho, y
cierra con una pregunta ligada al tema específico de esa pieza (outfit, postura o actitud) en
vez de repetir siempre "¿Y si Niki te dice lo mismo a ti?". El detalle completo de qué gancho y
qué CTA usa cada pieza está en `GUIONES.md`.

Seguimos sin tener visitas reales medidas todavía (la cuenta es nueva) — el ritual de los 2 pasos
de siempre (comentario fijado + historia con el link) sigue siendo la única forma de que alguien
llegue desde el video/carrusel hasta `holaniki.com`.

## Calendario de esta semana

| Día | Pieza | Formato |
|---|---|---|
| Mié 16-dic | regalo | Carrusel |
| Vie 18-dic | inseguro | Video |
| Dom 20-dic | cenafamiliar | Carrusel |
| Mar 22-dic | posar | Video |
| Sáb 26-dic | brindis | Carrusel |
| Lun 28-dic | salida | Carrusel |

(24-25 dic se saltan — Nochebuena y Navidad.)

## Pasos para subir cada pieza

**Carrusel (regalo, cenafamiliar, brindis, salida):**
1. Abre TikTok → Crear → Carga fotos (no "Subir video") → selecciona las 8 láminas en orden
   (`<slug>-1.png` a `<slug>-8.png`).
2. Pega el texto de TikTok de esa pieza (está en `GUIONES.md`).
3. Publica, y de inmediato **fija un comentario propio** con: "El link está en mi perfil 🔗".
4. Sube `historia-<slug>.png` como historia de Instagram, con el link directo (sticker de link)
   a `holaniki.com?src=story_<slug>`.
5. Repite en Instagram (carrusel de fotos) y Facebook con el texto de IG/FB.

**Video (inseguro, posar):**
1. Sube el archivo `<slug>.mp4` directo a TikTok/Reels/Facebook (ya trae voz y música de fondo
   integradas).
2. Pega el texto de TikTok de esa pieza.
3. Fija el comentario con el link, igual que en los carruseles.
4. Sube `historia-<slug>.png` como historia de Instagram con el link directo.

## Qué vamos a mirar en la próxima revisión

- Si cambiar el gancho de apertura y el CTA de cierre mueve las vistas/guardados respecto a las
  8 semanas anteriores (donde se usó siempre la misma fórmula).
- Si los CTA ligados a un eje específico (outfit/postura/actitud) generan más comentarios que el
  CTA genérico de siempre.
- Cómo rinden las 4 ocasiones nuevas de diciembre/enero (regalo de oficina, cena familiar de Año
  Nuevo, brindis de medianoche, primera salida del año) frente a las ocasiones ya probadas.
- Si la racha de publicar cada ~2 días se sostiene pese al parón de Navidad.

## Si cambia algún texto

Edita el HTML correspondiente y vuelve a exportar las imágenes:
```
node scripts/exportar-piezas.mjs contenido/semana-09/carrusel.html
node scripts/exportar-piezas.mjs contenido/semana-09/videos.html
```
Los videos (`inseguro.mp4`, `posar.mp4`) sí requieren rehacer la voz y el ensamblado con ffmpeg
si cambia el texto hablado — no basta con re-exportar las imágenes.
