# Trazo

Dibujos de caricatura en SVG hechos con una IA de texto: escribes qué quieres («una manzana mordida») y la IA escribe el dibujo como código, siempre con el mismo estilo (2D, contorno grueso, colores planos, fondo transparente). No es IA de imágenes.

Se descarga en SVG, en PNG o como **estampita para Bocón** (WebP con fondo transparente y borde blanco, igual que las imágenes de Bocón Estudio).

## Qué se puede hacer

| Modo | Qué sale | Para Bocón |
|---|---|---|
| **Estampita** | Un objeto o personaje con fondo transparente (512×512). Con «El mismo dibujo con otra cara» se pide el mismo dibujo feliz, triste, enojado, sorprendido, asustado, enamorado, dormido o pensativo | «Estampita para Bocón» (WebP con borde blanco) → *+ Imagen → Subir* |
| **Fondo** | Un lugar a pantalla completa, 16:9 (1920×1080) o 9:16 (1080×1920), sin personajes y con el centro despejado | «Fondo para Bocón» (WebP del tamaño del video) → *Fondo → Subir imagen* |
| **Personaje armable ✦** (solo Bocón Pro) | Un personaje de cuerpo entero con sus piezas en grupos `pieA`, `pieB`, `cuerpo`, `brazoA`, `brazoB` y `cabeza` (A es el lado derecho del personaje, a la izquierda de la imagen), sin ojos ni boca y con guías invisibles `ojoA`, `ojoB` y `boca` | «Marioneta para Bocón» (`.marioneta.svg`) → *+ Personaje → Importar*. Bocón arma la marioneta, le pone ojos listos y boca, y mueve brazos y pies |

«¿Le cambias algo?» y «Hacer otra versión» funcionan en los tres modos. Todo cuenta como un dibujo del mes.

## Galería pública

«Publicar en la galería» manda el dibujo (estampitas y fondos) a la tabla `trazo_galeria` como **pendiente**. Sale en la galería ([www.seakingsstudios.com/galeria-trazo](https://www.seakingsstudios.com/galeria-trazo)) cuando un administrador lo aprueba: los correos de `ADMIN_CORREOS` ven **Tu cuenta → Revisar la galería**, donde pueden corregir el nombre, aprobar o rechazar. Cada quien puede tener hasta 10 pendientes.

Para activarla, corre una vez `supabase/galeria.sql` en Supabase (**SQL Editor → New query**, pega y **Run**) y pon `ADMIN_CORREOS` en Vercel. Para quitar un dibujo ya aprobado: en Supabase, **Table Editor → trazo_galeria**, cambia su `estado` a `rechazado`.

## Cuentas y contador

Para dibujar hay que entrar con la cuenta de SeaKings, la misma de Bocón Estudio (mismo Supabase). Los dibujos se cuentan juntos con los de Bocón en la tabla `bocon_dibujos`: gratis 10 al mes y con Bocón Pro 30. Se renuevan el día 1 (hora de México). Si la IA falla, el dibujo no se cuenta.

Antes hay que tener corrido el SQL de Bocón (`supabase/esquema.sql` del repo de Bocón, parte «Dibujar con IA»).

## Publicarlo en Vercel

1. En Vercel: **Add New → Project** e importa este repo. No necesita comando de build.
2. Saca una llave de Gemini en [Google AI Studio](https://aistudio.google.com) → **Get API key**, en un **proyecto de Google distinto** al de Bocón, para que cada uno tenga su propio tope diario.
3. En el proyecto de Vercel: **Settings → Environment Variables** (abajo la lista) y luego **Deployments → Redeploy**.
4. En Supabase: **Authentication → URL Configuration → Redirect URLs**, agrega la dirección de Trazo (por ejemplo `https://trazo.vercel.app/**`) para que funcionen el enlace del correo y Google.
5. Agrega Trazo a tu aviso de privacidad: guarda el correo de la cuenta y cuántos dibujos lleva cada quien en el mes.

## Variables

| Variable | Para qué | Si no la pones |
|---|---|---|
| `GEMINI_API_KEY` | La IA que dibuja (nivel gratis de Google), del proyecto de Google de Trazo | La página avisa que falta la llave |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` | Las mismas de Bocón: cuentas y contador | La página avisa que faltan las cuentas |
| `DIBUJOS_GRATIS` y `DIBUJOS_POR_MES` | Dibujos al mes gratis y con Pro. **Pon los mismos números que en Bocón**: el contador es uno solo | 10 y 30 |
| `PRO_GRATIS` | Los mismos correos con Pro de regalo que en Bocón | Nadie tiene Pro de regalo aquí |
| `LOGIN_GOOGLE` | `1` si activaste Google en Supabase (igual que en Bocón) | Solo se entra con código por correo |
| `BOCON_URL` | La dirección de Bocón, para el enlace «Con Bocón Pro…» | Lleva a seakingsstudios.com |
| `GEMINI_MODELOS` | Modelos a probar en orden, separados por comas | `gemini-flash-latest,gemini-flash-lite-latest` |
| `LIMITE_POR_HORA` | Freno extra contra ráfagas, por persona | 20 |
| `ADMIN_CORREOS` | Correos que revisan la galería (separados por comas) | Nadie puede aprobar dibujos |
| `FAL_KEY` y `FAL_MODELO` | Respaldo con fal.ai cuando Gemini ya no responde. **Cobra de tus créditos** | Solo se usa Gemini |

## Cómo funciona

- `index.html`: toda la página. Limpia el SVG otra vez antes de mostrarlo y lo muestra como imagen, así nunca corre código.
- `api/dibujar.js`: función de Vercel. Revisa la cuenta y el contador del mes, tiene las instrucciones fijas del estilo (`ESTILO`, las mismas que en Bocón), llama a Gemini y, si se acaba el límite y hay `FAL_KEY`, a fal.ai. Quita del SVG todo lo que no sea figura (scripts, enlaces, imágenes de fuera).
- `api/_cuentas.js`: cuentas de Supabase, si es Pro, si es administrador y el contador. `api/config.js`: lo que la página necesita para entrar a la cuenta. `api/_svg.js`: la limpieza del SVG.
- `api/galeria.js`: la galería. `GET /api/galeria` da los aprobados (con permiso para que el sitio oficial los lea), `GET /api/galeria?svg=<id>` da el dibujo como imagen, y publicar y revisar van por `POST` con la cuenta.
- `vendor/supabase.js`: cliente de Supabase (licencia MIT), el mismo de Bocón.
- `manifest.webmanifest`, `sw.js` e `icons/`: para instalar Trazo como app (botón «Instalar» arriba). Si cambias la página y quieres forzar que se actualice en las apps instaladas, sube `CACHE` en `sw.js`.
- «¿Le cambias algo?» manda el dibujo actual con el cambio. «Hacer otra versión» pide una variación.
- La lista «Tus dibujos» se guarda solo en el navegador de cada quien.

## Sobre los límites

- El nivel gratis de Gemini tiene un tope de peticiones por día por proyecto; cuando se acaba, la página dice que se intente más tarde. Los topes exactos se ven en AI Studio.
- En el nivel gratis, Google puede usar lo que se manda para mejorar sus productos. La página lo avisa en «Preguntas».
- El freno por hora vive en la memoria de la función: es solo contra ráfagas; el tope real es el del mes. Si activas `FAL_KEY`, pon un tope de gasto en fal.ai.
- Gemini piensa antes de dibujar y lo que piensa cuenta dentro del tope de tokens: si piensa de más, el SVG llega cortado. Por eso se le pide pensar poco (`thinkingLevel: low`; en los modelos 2.5, `thinkingBudget`). Si un modelo llega cortado o vacío, se prueba el siguiente.
- La IA tiene 90 s (`TIEMPO_IA` en `api/dibujar.js`); la función, 120 s (`vercel.json`), y la página espera 110 s. Así siempre se contesta y, si la IA falla, el dibujo se devuelve al contador.
- Si un dibujo falla, en Vercel → **Logs** busca `[dibujar]`: dice qué modelo se usó, cuánto tardó, cuántos tokens pensó y dibujó, y por qué falló (`cortado`, `tiempo`, `agotado`, `error-503`…).

## Cambiar el estilo

Todo el estilo está en `api/dibujar.js`: `ESTILO` (estampitas), `estiloFondo()` (fondos), `ESTILO_ARMABLE` (personajes armables) y `CARAS` (las otras caras). Si cambias el grosor o el color del contorno, también conviene cambiar el borde blanco de la estampita (`estampita()` en `index.html`).

## Idiomas (español, inglés, francés y portugués)

La página se escribe en español y `idiomas.js` cambia los textos en pantalla según el idioma del navegador o el que la persona elija en el selector (se recuerda en todo seakingsstudios.com). Google siempre lee la versión en español.

- **Para traducir un texto nuevo o cambiado**, agrega una línea en `idiomas-dic.js`: `español | inglés | francés | portugués`. El español debe ir igual que en la página; `{0}`, `{1}` son las partes que cambian. Lo que no esté ahí sale en español.
- Para probar un idioma: agrega `?lang=en`, `?lang=fr` o `?lang=pt` a la dirección.
- Al cambiar el diccionario, sube `CACHE` en `sw.js` para que llegue a las apps instaladas.
