# ChatGPT X para Android

Primera versión del port: una app de pantalla completa que muestra la web oficial de ChatGPT
dentro de una WebView, con soporte para ultrawide y pantallas con recorte.

## Qué incluye

- Pantalla completa sin barras; las barras aparecen solo al deslizar desde el borde.
- Contenido a escala 1:1 en todo el ancho, sin zoom ni estiramiento, en cualquier proporción (incluido 21:9).
- Se aparta solo del recorte de cámara y del teclado; el resto llega hasta los bordes.
- Archivos adjuntos, micrófono para voz (permiso de audio), y botón atrás navega en el historial.
- Compilación en GitHub Actions: el APK sale como artefacto del workflow `android-apk`.

## Qué no incluye todavía

- El cliente nativo de ChatGPT X (API, chats locales, voz en tiempo real, Codex, dictado).
  Hoy depende de Objective-C, UIKit y un runtime web para jailbreak, así que no se traduce línea a línea.
- Inicio de sesión con Google dentro de la WebView: Google puede bloquearlo. Con correo y contraseña funciona.
- Descargas de archivos generados (blob:), que requieren un puente propio.

## Compilar

Con GitHub Actions: pestaña Actions → `android-apk` → Run workflow. El APK está en los artefactos.

En local (Android Studio): abrir la carpeta `android/` y pulsar Run.
