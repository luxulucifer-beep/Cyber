CYBER CAM PRO 4.0 - PREPARACIÓN PARA APK ANDROID
================================================

IMPORTANTE
----------
Este paquete es el PROYECTO FUENTE para generar el APK. No contiene un APK
ya compilado. Para compilarlo se necesita un computador con Android Studio
y el SDK de Android.

REQUISITOS
----------
- Node.js 20 o superior
- Android Studio y Android SDK
- JDK compatible con la versión de Android Gradle Plugin instalada por
  Android Studio
- Un servidor CYBER CAM PRO publicado con HTTPS

PASOS
-----
1. Descomprime el ZIP en tu computador.
2. Abre una terminal dentro de la carpeta cyber_cam_pro_android.
3. Ejecuta: npm install
4. Ejecuta: npx cap add android
5. Ejecuta: npx cap sync android
6. Ejecuta: npx cap open android
7. En Android Studio espera la sincronización de Gradle.
8. Para probar, conecta un teléfono con depuración USB y pulsa Run.
9. Para crear el APK: Build > Build Bundle(s) / APK(s) > Build APK(s).

El APK de depuración suele quedar en:
android/app/build/outputs/apk/debug/app-debug.apk

CONFIGURACIÓN DEL SERVIDOR
--------------------------
En la pantalla de login de la app escribe la URL HTTPS real del servidor
que ejecuta el backend CYBER CAM PRO, por ejemplo:
https://tu-dominio.cl

No uses localhost en el teléfono: localhost apuntaría al propio Android,
no al computador o servidor remoto.

NOTAS TÉCNICAS
--------------
- La app es una base Android con Capacitor y pantalla de login.
- El backend Node/Express y PostgreSQL deben estar desplegados por separado.
- El backend original debe configurar CORS para el origen de la app y
  permitir credenciales/cookies. La política SameSite y el dominio de
  cookies deben ajustarse al dominio de la API y probarse en Android.
- Para una app publicada conviene sustituir la autenticación basada en
  cookie web por un flujo móvil con tokens almacenados en almacenamiento
  seguro, por ejemplo un plugin de almacenamiento seguro.
- La cámara solicita permiso al usuario. No se activa a escondidas.
- El panel, la galería persistente, grabación, cámaras IP y notificaciones
  aún deben integrarse; este paquete no afirma que estén terminadas.
- Antes de producción, configura HTTPS, CORS limitado a orígenes propios,
  protección CSRF cuando corresponda, copias de seguridad y secretos fuertes.

Si no tienes computador, no podrás compilar localmente este proyecto con
Android Studio desde este paquete. Puedo adaptar los pasos a un servicio
de compilación en la nube, si lo necesitas.


COMPILAR DESDE EL TELÉFONO (SIN PC)
-----------------------------------
Se puede iniciar la compilación desde el navegador del teléfono usando
GitHub Actions, pero el APK se compila en servidores en la nube, no dentro
del teléfono.

1. Crea una cuenta en GitHub si todavía no tienes una.
2. Crea un repositorio nuevo y privado llamado cyber-cam-pro.
3. Sube los archivos del proyecto al repositorio (no subas el ZIP como un
   único archivo; sube el contenido descomprimido).
4. Abre la pestaña Actions del repositorio.
5. Selecciona "Build CYBER CAM PRO APK" y pulsa "Run workflow".
6. Cuando termine correctamente, abre la ejecución y descarga el artefacto
   "cyber-cam-pro-debug-apk".
7. Descomprime el artefacto y abre app-debug.apk en Android para instalarlo.
   Android puede pedir autorización para instalar desde esa fuente.

Este flujo genera un APK DEBUG para pruebas, no una versión firmada para
publicar en Google Play. El APK requiere que el backend esté desplegado con
HTTPS y que su dirección se introduzca en la pantalla de acceso.
