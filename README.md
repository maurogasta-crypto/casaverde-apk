# Casa Verde (APK)

La app de Android de Casa Verde: un WebView que abre el panel publicado (`https://casaverdecanas.com.br/interno/`) y le suma avisos en el teléfono.

- **Se actualiza sola**: la app abre la página publicada. Sólo hace falta una APK nueva cuando cambia la parte de Android (permisos, avisos).
- **Avisos sin servidor**: la página le pasa a la app la agenda de la persona (`CasaNativa.agendar(json)`: `[{id, h, m, dias, titulo, texto, ruta}]`) y la app deja una alarma por aviso, que se repite sola. Los pedidos personales los ve la página al abrir y llama a `CasaNativa.avisar(id, titulo, texto, ruta)`. `CasaNativa.vaciar()` borra la agenda (al salir de la cuenta).
- **Sin pantalla de bloqueo**: a diferencia de Casa de Puntos, no se muestra sobre el bloqueo (hay datos de clientes y plata).
- **Los enlaces de afuera** (WhatsApp, teléfono, mapas) se abren con la app del teléfono.

## Compilación y firma

`.github/workflows/apk.yml` compila y firma con la llave de Casa Verde, guardada **sólo** en los secretos del repo: `FIRMA_JKS` (el `.jks` en base64), `FIRMA_STORE_PASS`, `FIRMA_KEY_PASS`; alias `casaverde`. La llave **no está en el código**. Cada APK sale al release `ultimo`.
Una vez compilada la primera, se copia la huella SHA-256 que imprime el paso «Verificar la firma» a la variable del repo `HUELLA_ESPERADA` (Settings → Secrets and variables → Actions → Variables): desde ahí, una APK con otra llave no se publica.
**Si se pierde la llave no se pueden instalar actualizaciones encima: guardar una copia fuera del teléfono.**

## Instalar

Bajar `CasaVerde.apk` del release `ultimo` y tocarla (hay que permitir «instalar apps desconocidas» a quien la abre). La primera vez pide permiso para mostrar avisos.
