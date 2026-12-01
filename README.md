# reimagined-disco · Timer de rutina

Temporizador de entrenamiento para el móvil. Cada archivo `.html` es una app
completa y autónoma: sin dependencias, sin servidor y sin datos que salgan del
navegador. Se abre y funciona.

**`index.html` es siempre la rutina del mes en curso** (ahora, **diciembre de
2026**). Los meses anteriores se archivan con su nombre (ver [Archivo](#archivo)).

## Cómo usarlo

1. Abre la página publicada (GitHub Pages, rama `main`, raíz) en el navegador
   del móvil. Mejor aún: **«Añadir a pantalla de inicio»** para usarla como app.
2. En la pantalla de inicio, revisa lo que viene preseleccionado:
   - **Semana del plan**: se elige sola por la fecha de hoy.
   - **Sesión de hoy** (A / B): la propone el calendario del mes. Si te saltaste
     una sesión, elige la que tocaba, no la del calendario.
   - **Versión de hoy**: la completa o la reducida, para los días sin tiempo.
   - **Interruptores**: siempre arrancan apagados. Actívalos solo si hoy se
     cumple su condición, que está escrita debajo de cada uno.
3. Elige el **modo de avance** (automático, solo en los cambios de ejercicio o
   confirmando cada fase) y pulsa **▶ Empezar sesión**.

Durante la sesión, el timer narra cada fase: calentamiento articulación por
articulación, cada serie con su **metrónomo de tempo** (pitido grave al bajar,
agudo al subir y seco en las pausas), los descansos con qué hacer en ellos y una
cuenta atrás «colócate» antes de cada ejercicio.

| Control | Qué hace |
|---|---|
| ▶ / ⏸ | Empieza o pausa |
| ⏭ | Salta a la fase siguiente. En las series al máximo, se pulsa al fallar |
| ⏮ | Vuelve a la fase anterior |
| Espacio / ← → | Lo mismo con teclado |
| 🔇 | Silencia el audio |

### Que no se apague la pantalla

La app usa Wake Lock, un vídeo mudo en bucle y un re-anclado al tocar la
pantalla. **Nada de eso funciona dentro de un visor embebido** (la vista previa
de una app de chat o de un gestor de archivos, por ejemplo). Ábrela siempre en
el navegador real del móvil, desde la URL `https://` de GitHub Pages o desde el
icono de la pantalla de inicio.

## Diciembre 2026: casa A/B, un solo formato

Un único formato para todo el mes: **sesión en casa de ~30 min** (A con
dominada prona, B con chin-up supino) y **versión reducida de ~14 min**. La
semana solo decide qué interruptores están desbloqueados.

- **Novedades**: tracción 5×5 y pike con los pies elevados en una silla (3×4).
- **Interruptores**: «Dormí poco» quita la pausa arriba en la tracción; «Hoy
  sin barra» la cambia a fila australiana bajo una mesa; «Freno de tracción»
  la deja en 5×4; «Pike: de 3×4 a 3×5» es la subida por mérito (desde la
  semana 3); «Freno del pike» vuelve al pike en el suelo 3×5.
- **Single-leg RDL**: cada descanso recuerda apuntar las pérdidas de esa serie,
  pierna por pierna.

## Archivo

| Archivo | Rutina |
|---|---|
| [`index.html`](index.html) | **Diciembre 2026** (actual) |
| [`timer-rutina-noviembre-2026.html`](timer-rutina-noviembre-2026.html) | Noviembre 2026 |
| [`timer-rutina-octubre-2026.html`](timer-rutina-octubre-2026.html) | Octubre 2026 |
| [`timer-rutina-septiembre-2026.html`](timer-rutina-septiembre-2026.html) | Septiembre 2026 |
| [`timer-rutina-agosto-2026.html`](timer-rutina-agosto-2026.html) | Agosto 2026 |
| [`timer-rutina-julio.html`](timer-rutina-julio.html) | Julio 2026 |
| [`timer-rutina-junio.html`](timer-rutina-junio.html) | Junio 2026 |
| [`timer-rutina.html`](timer-rutina.html) | Agosto 2026 (versión anterior, sin nombre de mes) |

## Cambio de mes

1. **Archiva** el `index.html` actual renombrándolo a
   `timer-rutina-<mes>-<año>.html`, con el mes en minúsculas y en español
   (p. ej. `timer-rutina-noviembre-2026.html`). Usa `git mv` para conservar el
   historial.
2. **Sube** el timer nuevo como `index.html`.
3. **Actualiza este README**: el mes actual, su sección propia y la tabla del
   archivo.

```bash
git mv index.html timer-rutina-diciembre-2026.html
git commit -m "Archiva diciembre 2026"
cp /ruta/al/timer-2027-01.html index.html
git add -A && git commit -m "Enero 2027: nuevo index.html y documentación"
```

## Cómo se generan

Los timers no se editan a mano. Salen de un motor (plantilla HTML + script de
montaje) y de una ficha JSON por mes con las fases, los tempos y los textos.
Ese motor vive fuera de este repo. Antes de publicar cada timer, el script
comprueba que ninguna serie termine a mitad de repetición, que no se vea ninguna
etiqueta HTML en pantalla y que el JavaScript sea válido, y una prueba en
navegador sin pantalla recorre todas las combinaciones de semana, versión,
sesión e interruptores.

Desde noviembre de 2026, el motor admite **formatos distintos por semana en un
mismo timer**: cada fase indica en qué semanas existe.
