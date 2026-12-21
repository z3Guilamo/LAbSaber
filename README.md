# LAbSaber · versiones de las apps

Este repositorio, publicado con GitHub Pages, le dice a cada app de LAbSaber
cuál es su última versión en Google Play. **No contiene las apps**: las
actualizaciones se siguen instalando desde Play. La app solo lee su archivo
y, si hay una versión más nueva, avisa y abre su ficha en Play Store.

## Estructura

```
apps.json                          índice de las apps (lo usa index.html)
apps/<paquete>.json                versión de cada app (lo lee la app)
index.html                         página con la tabla de versiones
privacidad/<app>.html              política de privacidad de cada app (es + en)
ads/<paquete>.json                 anuncios propios de cada app (solo sin conexión)
ads/<app>/*.webp                   imágenes de esos anuncios (es + en)
.nojekyll                          GitHub Pages sirve los archivos tal cual
```

Cada app tiene su archivo, nombrado por su paquete de Play (el `applicationId`):

| App        | Paquete                    | Archivo                              |
|------------|----------------------------|--------------------------------------|
| Tile Match | `com.labsaber.tilebricked` | `apps/com.labsaber.tilebricked.json` |
| DomiNote   | `com.labsaber.dominotes`   | `apps/com.labsaber.dominotes.json`   |

## Formato de `apps/<paquete>.json`

```json
{
  "nombre": "Tile Match",
  "paquete": "com.labsaber.tilebricked",
  "tienda": "https://play.google.com/store/apps/details?id=com.labsaber.tilebricked",
  "ultima": 13,
  "ultima_nombre": "0.6.4",
  "minima": 1,
  "notas": { "es": "Texto corto del aviso.", "en": "Short update note." }
}
```

- `ultima`: **versionCode** de Android (el número entero del build, no el
  nombre) de la última versión **ya disponible en Play**. Si la app tiene
  un número menor, avisa con "Actualizar" / "Más tarde".
- `minima`: versionCode mínimo con el que se puede usar la app. Por debajo,
  el aviso es obligatorio y la app queda bloqueada hasta actualizar. Normalmente
  se deja en 1; súbelo solo cuando una versión vieja ya no deba usarse.
- `ultima_nombre`, `nombre`, `paquete`, `tienda`: informativos (la tabla de
  `index.html`). Las apps no los necesitan.
- `notas`: opcional; texto corto que se muestra en el aviso (`es` en español,
  `en` en los demás idiomas). Vacío = solo el aviso.

La URL de cada app es:

```
https://<usuario>.github.io/LAbSaber/apps/<paquete>.json
```

## Al publicar una versión

1. Sube el AAB a Play Console y espera a que la versión esté **disponible**
   (con un lanzamiento por fases, cuando llegue al 100 %).
2. Cambia `ultima` (y `ultima_nombre`) en el archivo de la app y haz push.
   Si lo cambias antes de que esté en Play, el aviso mandará a una ficha que
   todavía no tiene la actualización.
3. GitHub Pages tarda 1–2 minutos en publicarlo. Las apps lo leen al arrancar.

## Añadir una app nueva

1. Crea `apps/<paquete>.json` con el formato de arriba.
2. Añade una fila en `apps.json`.
3. En la app, al arrancar, descarga ese archivo (con `?t=<hora>` al final
   para saltarse la caché de GitHub Pages), compara `ultima` y `minima` con
   su versionCode y abre `tienda` (enlace `https://play.google.com/...`, no
   `market://`: en los Samsung `market://` pregunta entre Galaxy Store y Play).
   Ejemplos ya hechos:
   - Godot: `scripts/update_check.gd` de Tile Match.
   - Flutter: `lib/src/update_check.dart` de DomiNote (con pruebas en
     `test/update_check_test.dart`).
4. La app debe usar siempre el paquete de **producción** en la URL y en el
   enlace a Play, aunque la build de depuración tenga otro `applicationId`.

## Apps

- **Tile Match** (Godot): aviso desde la versión 0.6.3 (build 12).
- **DomiNote** (Flutter): aviso desde la versión 1.8.1 (build 18). La 1.8.0
  (build 17) no lo lleva.

## Políticas de privacidad

Cada app tiene su política en `privacidad/`, en español y en inglés en la
misma página (la URL es la que se pone en Play Console → Contenido de la app
→ Política de privacidad):

| App          | URL                                                            |
|--------------|----------------------------------------------------------------|
| Tile Bricked | https://z3guilamo.github.io/LAbSaber/privacidad/tilebricked.html |
| DomiNote     | https://z3guilamo.github.io/LAbSaber/privacidad/dominote.html    |

Si una app empieza a recoger datos nuevos (otro SDK, otro servicio), hay que
actualizar su política y la sección "Seguridad de los datos" de Play Console.

## Anuncios propios (`ads/<paquete>.json`)

Anuncios de la propia app que se muestran **solo sin conexión**, en lugar de
los de AdMob (con conexión nunca salen). Con conexión, la app descarga este
archivo y sus imágenes y los guarda; sin conexión usa lo guardado.

```json
{
  "version": 1,
  "banners": [
    {"id": "b_fotos", "accion": "settings",
     "img": {"es": "ads/dominote/b_fotos_es.webp", "en": "ads/dominote/b_fotos_en.webp"}}
  ],
  "intersticiales": [
    {"id": "i_personaliza", "accion": "settings",
     "img": {"es": "ads/dominote/i_personaliza_es.webp", "en": "ads/dominote/i_personaliza_en.webp"}}
  ]
}
```

- `img`: rutas relativas a la raíz del repositorio, una por idioma (`es`, `en`;
  si falta una, se usa la otra).
- `accion` al tocar el anuncio (funciona sin conexión): `settings` (Ajustes),
  `levels` (niveles) o `none`.
- Banners: proporción 6,4:1 (p. ej. 1280x200). Intersticiales: vertical 1080x1920.
- Para cambiar un anuncio, sube una imagen **con otro nombre** y actualiza el
  JSON: la app solo descarga las imágenes que aún no tiene y borra las que ya
  no aparecen en la lista.
- Por ahora solo los usa la versión de prueba de DomiNote (`apuntes_houseads`).
