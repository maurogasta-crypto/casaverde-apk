# Casa Verde (APK) — y plantilla para las demás apps del ecosistema

La app de Android de Casa Verde: un WebView que abre el panel publicado (`https://casaverdecanas.com.br/interno/`) y le suma avisos en el teléfono.

- **Se actualiza sola**: la app abre la página publicada. Sólo hace falta una APK nueva cuando cambia la parte de Android (permisos, avisos).
- **Avisos sin servidor**: la página le pasa a la app la agenda de la persona (`CasaNativa.agendar(json)`: `[{id, h, m, dias, titulo, texto, ruta}]`) y la app deja una alarma por aviso, que se repite sola. Los pedidos personales los ve la página al abrir y llama a `CasaNativa.avisar(id, titulo, texto, ruta)`. `CasaNativa.vaciar()` borra la agenda (al salir de la cuenta).
- **Sin pantalla de bloqueo**: a diferencia de Casa de Puntos, no se muestra sobre el bloqueo (hay datos de clientes y plata).
- **Los enlaces de afuera** (WhatsApp, teléfono, mapas) se abren con la app del teléfono.

- **Entrar una sola vez** (`Entrada.java`, 24-dic-2026): si Timón está en el teléfono, al abrir se le pide la sesión de esta app (se comprueban las dos firmas; la contraseña no viaja) y, si falta algo —confirmar el mail, que aprueben el pedido—, se muestra el aviso. Sin Timón, abre como siempre. `PROTOCOLO-APK.md` de `datos-taller`.

## Compilación y firma

`.github/workflows/apk.yml` compila y firma con la llave de Casa Verde, guardada **sólo** en los secretos del repo: `FIRMA_JKS` (el `.jks` en base64), `FIRMA_STORE_PASS`, `FIRMA_KEY_PASS`; alias `casaverde`. La llave **no está en el código**. Cada APK sale al release `ultimo`.
Una vez compilada la primera, se copia la huella SHA-256 que imprime el paso «Verificar la firma» a la variable del repo `HUELLA_ESPERADA` (Settings → Secrets and variables → Actions → Variables): desde ahí, una APK con otra llave no se publica.
**Si se pierde la llave no se pueden instalar actualizaciones encima: guardar una copia fuera del teléfono.**

## Instalar

Bajar `CasaVerde.apk` del release `ultimo` y tocarla (hay que permitir «instalar apps desconocidas» a quien la abre). La primera vez pide permiso para mostrar avisos.

## Hacer la misma app para otro sitio (BandoMaps, etc.)

Todo lo propio de una app está en **`app.properties`**; el resto es igual. En 8 pasos (el procedimiento completo, con los porqués, está en `protocolos/PROTOCOLO-APK.md` de `datos-taller`):

1. Crear el repo nuevo en GitHub (`<nombre>-apk`) y copiarle este contenido (sin `.git`): `git clone --depth 1 https://github.com/maurogasta-crypto/casaverde-apk <nombre>-apk && rm -rf <nombre>-apk/.git`.
2. Editar `app.properties`: nombre, paquete (`com.maurogasta.<nombre>`, no se cambia nunca después), sitio, página de inicio, alias de la llave y nombre del archivo.
3. Íconos: `python3 herramientas/iconos.py <icono-512.png>`.
4. En Termux (una sola vez `pkg install -y openjdk-17 gh` y `gh auth login`): `bash herramientas/crear-llave.sh maurogasta-crypto/<nombre>-apk <alias>`. Crea la llave y carga los tres secretos con una sola contraseña.
5. Subir al repo (`git push`): GitHub compila, firma y publica en el release `ultimo`.
6. Copiar la huella SHA-256 que imprime el paso «Verificar la firma» a la variable `HUELLA_ESPERADA` del repo (Settings → Secrets and variables → Actions → Variables).
7. Anotar las tres claves en la ficha de claves del panel (nombre, ruta, bóveda) y guardar los valores en la bóveda desde el panel; guardar la copia del `.jks` **fuera del teléfono**.
8. Instalar la APK del release en cada teléfono.

El sitio tiene que permitir ser abierto en un WebView (sin `X-Frame-Options` que importe: se abre como página completa) y, para avisos, llamar a `CasaNativa.agendar(json)` / `CasaNativa.avisar(...)` sólo si `window.CasaNativa` existe.

## Actualizaciones de la app

Cada compilación publica `version.json` junto a la APK. Al abrir (como mucho cada 6 h) la app lo compara con su número de compilación y, si hay una más nueva, ofrece «Actualizar» (baja la APK y Android la instala encima: misma firma). El panel puede ofrecer un botón con `CasaNativa.buscarActualizacion()`. Android no permite instalar en silencio una APK de afuera: la persona siempre toca «Instalar». Para que funcione, el repo (`repo=` en `app.properties`) tiene que ser público. La compilación instalada es `CasaNativa.compilacion()`.
