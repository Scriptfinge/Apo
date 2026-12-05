# 🌹 Live Rosas — contador de metas sobre tu LIVE de TikTok (Android)

## Qué hace
- Se conecta a tu LIVE y detecta **cada regalo**, quién lo envió y **cuántas monedas vale** (monedas = valor del regalo × cantidad).
- Dibuja **sobre TikTok** el contador de meta (como tu imagen): `META: 100 ROSAS`, `9 / 100`, barra de progreso, `¡Faltan 91 rosas!` y el texto de abajo.
- Alerta por cada regalo (`@usuario envió 5× Rose · 5 🪙`) y aviso cuando alguien te sigue.
- Total de monedas y regalos de la sesión + **top 3 de donadores**.
- Al llegar a la meta: el contador parpadea, vibra y muestra **¡META CUMPLIDA!**.
- Modo alternativo: medir la meta en **monedas** en vez de contar un regalo concreto.
- Todo se guarda aunque cierres la app. Arrastra el contador con el dedo para moverlo.

## Permisos que te pide
1. **Mostrar sobre otras apps** (superposición) — para dibujar el contador sobre TikTok.
2. **Notificaciones** (Android 13+) — el aviso fijo que mantiene la app viva en segundo plano.
3. Internet (automático).

## Cómo compilarla (una vez)
1. Instala **Android Studio** y abre la carpeta `LiveRosas`.
2. Deja que sincronice Gradle (descarga lo necesario; si pregunta por el wrapper, acepta).
3. Conecta tu celular con depuración USB y pulsa **Run ▶**, o usa *Build > Build APK(s)* y pasa el APK al celular.

## Cómo usarla
1. Crea una cuenta gratis en **eulerstream.com** y copia tu **API key** (el servicio que lee los eventos de tu LIVE).
2. En la app escribe tu usuario de TikTok (sin @) y pega la API key.
3. Pulsa **1. Dar permiso de superposición** y activa el permiso para Live Rosas.
4. Pulsa **2. Iniciar contador sobre TikTok**, abre TikTok y empieza tu LIVE.
5. Antes de salir en vivo usa **Probar regalo** para ver cómo se ve y moverlo a donde quieras.

## Ajustes
- **Regalos que cuentan**: por defecto `Rose,Rosa` (los nombres llegan normalmente en inglés: *Rose*).
- **Meta**: 100 por defecto. **Texto de abajo**: `{meta}` se reemplaza por el número.

## Importante
- Usa un servicio **no oficial** de terceros para leer el LIVE; TikTok puede cambiarlo y el plan gratis tiene límites (por ejemplo, conexiones de hasta 8 horas).
- El formato exacto de los mensajes no pude comprobarlo en vivo. Si un regalo no suma, mira el cuadro **"Último mensaje recibido"** en la pantalla principal y mándame ese texto para ajustar la lectura.
- La app **no puede terminar tu LIVE sola**: solo te avisa cuando llegas a la meta.
