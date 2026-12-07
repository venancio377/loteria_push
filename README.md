# Lotería Push

Notificaciones push con Firebase Cloud Messaging y un cantor de Lotería en un servidor Node.

**Autor:** Jonathan Venancio Aguilar Hernandez  
**Materia:** Desarrollo Móvil Integral · UTNG  
**Basado en:** Manual paso a paso con TDD del Prof. Anastacio Rodríguez García

## Descripción

Para esta actividad armé "Lotería Push": un cantor de Lotería que vive en un servidor Node y manda cada carta como notificación push (Firebase Cloud Messaging) a los teléfonos de la sala. Cuando alguien está a una carta de ganar le llega un aviso personal, y cuando alguien grita "¡Lotería!" el servidor lo comprueba y avisa a todos.

El repo tiene dos partes: `server/` (Node, sin dependencias para correr, con pruebas de `node --test`) y `app/` (Flutter). La regla que sigue todo el proyecto es que el push es un aviso y el servidor es la verdad, así que la app se vuelve a sincronizar con el estado de la sala si se pierde, se repite o llega desordenado un mensaje. Las 54 cartas llevan una pista original y dos cartas históricas cuyo nombre hoy resulta ofensivo se sustituyeron por "El Taco" y "El Elote".

## Estructura del proyecto

```text
loteria_push/
  app/
    pubspec.yaml
  app/lib/
    app.dart  main.dart
  app/lib/dominio/
    almacen.dart  api_juego.dart  cartas.dart  controlador.dart  evento.dart  lineas.dart  partida.dart  puerto_push.dart  sesion.dart
  app/lib/infra/
    almacen_prefs.dart  api_http.dart  canales_android.dart  fondo.dart  puerto_fcm.dart
  app/lib/presentacion/
    pantalla_cantor.dart  pantalla_inicio.dart  pantalla_juego.dart  vms.dart
  app/test/
    controlador_test.dart  evento_lineas_test.dart  falsos.dart  pantalla_test.dart  partida_test.dart
  server/
    baraja.js  enviador.js  lineas.js  mensajes.js  package.json  sala.js  servidor.js
  server/test/
    baraja.test.js  lineas.test.js  mensajes.test.js  sala.test.js  servidor.test.js
```

## Cómo correrlo

Todo esto se corre desde la terminal de Visual Studio Code, parado en la carpeta de la app (`app/`). El repo trae solo el código (`lib/`, `test/` y `pubspec.yaml`), por eso el primer paso es generar la plataforma Android:

```bash
cd app
flutter create .
flutter pub get
flutter test
flutter run --dart-define=SERVIDOR=http://10.0.2.2:8080
```

`flutter create .` no pisa el código de `lib/`; solo agrega las carpetas `android/`, `ios/` y las demás que faltan. Si `flutter pub get` se queja de alguna versión, borra esa línea del `pubspec.yaml` y mete el paquete con `flutter pub add`, que siempre elige una versión compatible.

### Configuración de Android

Primero tienes que crear un proyecto en la consola de Firebase y correr, dentro de `app/`: `flutterfire configure`. Eso registra tus apps en Firebase y genera `lib/firebase_options.dart`, el archivo que `main.dart` y `fondo.dart` importan. Sin ese archivo la app no compila, pero `flutter test` sí corre, ya que las pruebas no lo importan.

En `android/app/src/main/AndroidManifest.xml`, fuera de `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.POST_NOTIFICATIONS"/>
```

El permiso `INTERNET` hay que meterlo a mano: Flutter lo trae solo en debug y, si se olvida, todo jala en desarrollo y la versión de producción no puede hablar con el servidor.

Dentro de `<application>`, para desarrollar contra un servidor local por http (`10.0.2.2` es el "localhost" del emulador) y para el canal predeterminado:

```xml
<application
    android:usesCleartextTraffic="true"   <!-- SOLO para desarrollo; en producción usa https -->
    ...>
  <meta-data
      android:name="com.google.firebase.messaging.default_notification_channel_id"
      android:value="cartas" />
</application>
```

La cuenta de servicio de Firebase (el JSON de la llave privada) es solo para el servidor: jamás dentro de la app, jamás en GitHub. Se le entrega al servidor con la variable de entorno `GOOGLE_APPLICATION_CREDENTIALS`.

En un teléfono real no sirve `10.0.2.2`; usa la IP de tu computadora.

## Servidor (Node)

Desde la carpeta `server/`:

```bash
cd server
node --test
node servidor.js
```

Para probarlo a mano, con el servidor corriendo (en otra terminal):

```bash
curl -X POST http://localhost:8080/salas
curl -X POST http://localhost:8080/salas/K7M2P/unirse -H "content-type: application/json" -d "{\"nombre\":\"Ana\",\"destino\":null}"
curl -X POST http://localhost:8080/salas/K7M2P/cantar -H "x-cantor-clave: LA_CLAVE"
curl "http://localhost:8080/salas/K7M2P/estado?desde=0"
```

El id de la sala (`K7M2P`) y la clave del cantor salen de la respuesta del primer comando.

## Generar el APK para el teléfono

Ya con la configuración de Android lista, desde la misma carpeta:

```bash
cd app
flutter build apk
```

El archivo queda en `build\app\outputs\flutter-apk\app-release.apk`. Lo pasas al teléfono (cable USB, Drive o como prefieras), lo abres y aceptas instalar apps de origen desconocido. Igual, con el teléfono conectado y la depuración USB activa, puedes correrla directo con `flutter run`.

## Capturas de la app funcionando

Capturas tomadas en el celular con la app corriendo:

<img src="capturas/app/app_1.jpg" alt="Pantalla para unirse o crear una sala" width="240">

## Pruebas con TDD, ronda por ronda

Cada ronda sigue el ciclo del manual: primero la prueba falla en rojo porque el código todavía no existe, luego se escribe lo mínimo para que pase en verde y al final se ordena sin romper nada.

### Ronda 1. Preparar Firebase, Android e iOS

**Código:** `app/pubspec.yaml`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `cd app && flutter test`.

🟢 **Verde**

_Captura pendiente_

### Ronda 2. El servidor primero: la baraja y las reglas (TDD en Node)

**Código:** `server/package.json`, `server/baraja.js`, `server/lineas.js`

**Pruebas:** `server/test/baraja.test.js`, `server/test/lineas.test.js`

```bash
cd server
node --test test/baraja.test.js
```

```bash
cd server
node --test test/lineas.test.js
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

_Captura pendiente_

🟢 **Verde** (con el código de la ronda la prueba pasa)

_Captura pendiente_

### Ronda 3. Armar mensajes push correctos

**Código:** `server/mensajes.js`

**Pruebas:** `server/test/mensajes.test.js`

```bash
cd server
node --test test/mensajes.test.js
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

_Captura pendiente_

🟢 **Verde** (con el código de la ronda la prueba pasa)

_Captura pendiente_

### Ronda 4. La sala: reglas, autorización y trampas

**Código:** `server/sala.js`

**Pruebas:** `server/test/sala.test.js`

```bash
cd server
node --test test/sala.test.js
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

_Captura pendiente_

🟢 **Verde** (con el código de la ronda la prueba pasa)

_Captura pendiente_

### Ronda 5. El servidor HTTP y el envío seguro

**Código:** `server/enviador.js`, `server/servidor.js`

**Pruebas:** `server/test/servidor.test.js`

```bash
cd server
node --test test/servidor.test.js
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

_Captura pendiente_

🟢 **Verde** (con el código de la ronda la prueba pasa)

_Captura pendiente_

### Ronda 6. La app: parsear lo que llega y mantener la partida

**Código:** `app/lib/dominio/evento.dart`, `app/lib/dominio/lineas.dart`, `app/lib/dominio/cartas.dart`, `app/lib/dominio/partida.dart`

**Pruebas:** `app/test/evento_lineas_test.dart`, `app/test/partida_test.dart`

```bash
cd app
flutter test test/evento_lineas_test.dart
```

```bash
cd app
flutter test test/partida_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

_Captura pendiente_

🟢 **Verde** (con el código de la ronda la prueba pasa)

_Captura pendiente_

### Ronda 7. Puertos, doble de pruebas y el controlador

**Código:** `app/lib/dominio/api_juego.dart`, `app/lib/dominio/puerto_push.dart`, `app/lib/dominio/almacen.dart`, `app/lib/dominio/sesion.dart`, `app/test/falsos.dart`, `app/lib/dominio/controlador.dart`

**Pruebas:** `app/test/controlador_test.dart`

```bash
cd app
flutter test test/controlador_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

_Captura pendiente_

🟢 **Verde** (con el código de la ronda la prueba pasa)

_Captura pendiente_

### Ronda 8. El adaptador de Firebase: tres estados de la app

**Código:** `app/lib/infra/puerto_fcm.dart`, `app/lib/infra/fondo.dart`, `app/lib/infra/canales_android.dart`, `app/lib/infra/api_http.dart`, `app/lib/infra/almacen_prefs.dart`

Esta ronda no trae archivo de pruebas propio; se checa que todo siga en verde con `cd app && flutter test`.

🟢 **Verde**

_Captura pendiente_

### Ronda 9. Pantallas, ViewModels y el arranque

**Código:** `app/lib/presentacion/vms.dart`, `app/lib/presentacion/pantalla_inicio.dart`, `app/lib/presentacion/pantalla_juego.dart`, `app/lib/presentacion/pantalla_cantor.dart`, `app/lib/app.dart`, `app/lib/main.dart`

**Pruebas:** `app/test/pantalla_test.dart`

```bash
cd app
flutter test test/pantalla_test.dart
```

🔴 **Rojo** (la prueba falla porque el código todavía no existe)

_Captura pendiente_

🟢 **Verde** (con el código de la ronda la prueba pasa)

_Captura pendiente_

## Nota

El código está tal cual viene en el manual. Lo único que cambié fue la sangría, que venía con espacios especiales del Word y rompe el YAML y Dart.
