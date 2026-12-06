# app-ads.txt para AdMob

AdMob comprueba este archivo para autorizar a los vendedores de anuncios. Sin él, la verificación de la app falla y algunos anuncios se sirven peor.

## Contenido exacto

```
google.com, pub-5760333663325751, DIRECT, f08c47fec0942fa0
```

Una sola línea, texto plano, sin comillas y sin nada más. Ya está en el repositorio:

- `app-ads.txt` (raíz)
- `docs/app-ads.txt`
- `docs/privacy/app-ads.txt`

## Dónde tiene que estar

En la **raíz del dominio que aparece como sitio web del desarrollador en la ficha de Google Play**, con esta forma:

```
https://TU-DOMINIO/app-ads.txt
```

AdMob ha buscado en estos cuatro y los cuatro dan 404:

- `https://ghovo-privacidad.skacristian.chatgpt.site/app-ads.txt`
- `http://ghovo-privacidad.skacristian.chatgpt.site/app-ads.txt`
- `https://skacristian.chatgpt.site/app-ads.txt`
- `http://skacristian.chatgpt.site/app-ads.txt`

Comprobado ahora mismo: `ghovo-privacidad.skacristian.chatgpt.site` responde 200 en su portada, pero no existe el archivo en la raíz. `skacristian.chatgpt.site` no responde en la raíz.

## Opción A: subirlo a tu sitio actual

Si los sitios de ChatGPT Sites te dejan añadir archivos, crea `app-ads.txt` en la **raíz** del sitio (no dentro de una carpeta) y pega la línea. Después, en AdMob, pulsa **Rastrear** y espera; suele tardar entre unas horas y un par de días.

Requisitos que AdMob comprueba:

- Responde **200** en `https://…/app-ads.txt` (sin redirecciones a otra página).
- Se sirve como texto plano, no como `text/html`.
- El dominio coincide **exactamente** con el de la ficha de Play (si en Play pone `www`, tiene que ser con `www`).

## Opción B: GitHub Pages (gratis y bajo tu control)

1. En GitHub, `skaplasma/ghovo` → **Settings → Pages**.
2. Source: `Deploy from a branch`, rama `main`, carpeta **`/docs`**.
3. Guarda. En un par de minutos el sitio está en:

```
https://skaplasma.github.io/app-ads.txt
```

4. En **Play Console → Presencia en la tienda → Ficha de la app → Sitio web**, cambia el sitio del desarrollador por:

```
https://skaplasma.github.io
```

5. En AdMob, vuelve a lanzar la verificación.

> El archivo ya está en `docs/app-ads.txt`, así que con activar Pages queda publicado sin tocar nada más.

## Dos avisos

- **Cambiar el sitio web en Play** es lo que hace que AdMob mire el dominio nuevo. No sirve de nada subir el archivo a un dominio que no esté en la ficha.
- La verificación **no es instantánea**: AdMob rastrea cada cierto tiempo. Después de corregirlo, dale margen y comprueba el estado en AdMob → Aplicaciones → GHOVO → app-ads.txt.

---

# Guía paso a paso (para hacerlo hoy)

## Parte 1 · Play Console: cambiar las dos URLs

1. Abre **https://play.google.com/console** y entra en la app **GHOVO**.
2. En el menú de la izquierda, baja hasta **Presencia en la tienda** y pulsa **Ficha principal**.
3. Baja hasta el bloque de contacto. En el campo **Sitio web** borra lo que haya y pega:

   ```
   https://skaplasma.github.io
   ```

4. Pulsa **Guardar** abajo a la derecha.
5. Ahora ve a **Contenido de la app** (menú izquierdo) y busca **Política de privacidad**.
   - Si no aparece ahí, está en **Presencia en la tienda → Configuración de la ficha**.
6. Cambia la dirección por:

   ```
   https://skaplasma.github.io/privacy/
   ```

7. Pulsa **Guardar**.
8. Si Play pide enviar los cambios a revisión, hazlo: **Enviar para revisión**. Los cambios de ficha también pasan revisión, pero suelen ser rápidos.

> Mientras se revisa, deja el sitio de ChatGPT Sites publicado. No borres nada hasta que Play muestre las URLs nuevas.

## Parte 2 · AdMob: lanzar la verificación

1. Abre **https://apps.admob.com** y entra en **Aplicaciones**.
2. Elige **GHOVO (Android)**.
3. Entra en **app-ads.txt** (a veces aparece como «Verificación de app-ads.txt»).
4. Pulsa **Rastrear** o **Comprobar si hay actualizaciones**.
5. Espera. El estado pasa de *No encontrado* a *Verificado*. Puede tardar **entre unas horas y 48 horas**.

## Parte 3 · Comprobar que está bien antes de esperar

Abre estas tres direcciones en el navegador del móvil:

| Dirección | Debe salir |
|---|---|
| `https://skaplasma.github.io/app-ads.txt` | Una línea de texto: `google.com, pub-5760333663325751, DIRECT, f08c47fec0942fa0` |
| `https://skaplasma.github.io/privacy/` | La política de privacidad |
| `https://skaplasma.github.io/` | La portada con el botón de Google Play |

Si el archivo se **descarga** en vez de mostrarse, es normal; lo que importa es que exista y responda.

## Si algo falla

- **AdMob sigue en 404 tras 48 h**: comprueba que en Play el sitio web empieza por `https://` y **no** lleva barra ni ruta al final (`https://skaplasma.github.io`, no `https://skaplasma.github.io/`).
- **Play no deja guardar la URL**: debe ser un dominio real, sin acortadores. `github.io` está aceptado.
- **Cambiaste la URL pero AdMob mira la vieja**: AdMob lee la ficha de Play, y Play tarda en publicar los cambios de ficha. Espera a que la ficha muestre la nueva dirección.
- **Quieres volver atrás**: el sitio de ChatGPT Sites sigue en pie; solo hay que devolver la URL en Play.
