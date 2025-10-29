# ⚡ COMANDOS RÁPIDOS - App Pasajero

Guía de referencia rápida para comandos comunes en el desarrollo de la aplicación.

---

## 🚀 INICIO RÁPIDO

### Configuración Inicial
```bash
# Clonar y entrar al proyecto
cd app_pasajero

# Instalar dependencias
flutter pub get

# Verificar configuración
flutter doctor -v

# Ver dispositivos conectados
flutter devices
```

---

## 🔧 DESARROLLO

### Ejecutar la Aplicación

```bash
# Modo debug (desarrollo)
flutter run

# Modo release (más rápido)
flutter run --release

# En dispositivo específico
flutter run -d <device-id>

# Hot reload (durante ejecución)
# Presionar 'r' en la terminal

# Hot restart (durante ejecución)
# Presionar 'R' en la terminal

# Abrir DevTools
# Presionar 'v' en la terminal
```

### Compilar

```bash
# APK Debug
flutter build apk --debug

# APK Release
flutter build apk --release

# APK Split por ABI (más liviano)
flutter build apk --split-per-abi

# App Bundle (para Play Store)
flutter build appbundle --release

# Ver información del build
flutter build apk --release -v
```

### Ubicación de Builds

```bash
# APK Debug
build/app/outputs/flutter-apk/app-debug.apk

# APK Release
build/app/outputs/flutter-apk/app-release.apk

# APK por ABI
build/app/outputs/flutter-apk/app-armeabi-v7a-release.apk
build/app/outputs/flutter-apk/app-arm64-v8a-release.apk
build/app/outputs/flutter-apk/app-x86_64-release.apk

# App Bundle
build/app/outputs/bundle/release/app-release.aab
```

---

## 📦 DEPENDENCIAS

### Gestión de Paquetes

```bash
# Instalar dependencias
flutter pub get

# Actualizar dentro de restricciones
flutter pub upgrade

# Actualizar sin restricciones (cuidado)
flutter pub upgrade --major-versions

# Ver dependencias instaladas
flutter pub deps

# Ver dependencias desactualizadas
flutter pub outdated

# Agregar nueva dependencia
flutter pub add nombre_paquete

# Agregar dev dependency
flutter pub add --dev nombre_paquete

# Remover dependencia
flutter pub remove nombre_paquete

# Limpiar cache de paquetes
flutter pub cache repair
```

---

## 🧹 LIMPIEZA

### Limpiar Archivos de Build

```bash
# Limpieza básica de Flutter
flutter clean

# Limpieza completa (Flutter + paquetes)
flutter clean
flutter pub get

# Limpiar solo build de Android
cd android
./gradlew clean
cd ..

# Eliminar archivos generados
rm -rf build/
rm -rf android/app/build/
rm pubspec.lock
flutter pub get
```

---

## 🐛 DEBUGGING

### Logs y Depuración

```bash
# Ver logs en tiempo real
flutter logs

# Ver logs filtrados
flutter logs | grep "app_pasajero"

# Logs solo de errores
flutter logs --verbose

# Depuración en Chrome DevTools
flutter run --observatory-port=8888 --disable-service-auth-codes
# Luego abrir: chrome://inspect

# Analizar rendimiento
flutter run --profile
```

### Inspeccionar App

```bash
# Abrir Flutter DevTools
flutter pub global activate devtools
flutter pub global run devtools

# Inspector de widgets
# Durante ejecución: presionar 'i'

# Análisis de memoria
# DevTools > Memory tab

# Performance overlay
# Durante ejecución: presionar 'p'
```

---

## 🧪 TESTING

### Ejecutar Tests

```bash
# Todos los tests
flutter test

# Test específico
flutter test test/services/local_storage_test.dart

# Tests con cobertura
flutter test --coverage

# Ver reporte de cobertura (requiere lcov)
genhtml coverage/lcov.info -o coverage/html
open coverage/html/index.html  # En macOS
xdg-open coverage/html/index.html  # En Linux
start coverage/html/index.html  # En Windows

# Tests de integración
flutter test integration_test/

# Tests en dispositivo
flutter drive --target=test_driver/app.dart
```

---

## 📊 ANÁLISIS DE CÓDIGO

### Linter y Análisis

```bash
# Analizar código
flutter analyze

# Analizar con más detalle
flutter analyze --verbose

# Formatear código
dart format .

# Formatear archivo específico
dart format lib/main.dart

# Formatear y sobrescribir
dart format -o write .

# Ver issues de formato sin cambiar
dart format -o show .
```

---

## 🔍 INFORMACIÓN DEL PROYECTO

### Información General

```bash
# Versión de Flutter
flutter --version

# Información del dispositivo
flutter devices -v

# Información de configuración
flutter config

# Doctor completo
flutter doctor -v

# Canales disponibles
flutter channel

# Cambiar de canal
flutter channel stable
flutter upgrade

# Ver variables de entorno Flutter
flutter config --list
```

---

## 📱 ANDROID ESPECÍFICO

### ADB (Android Debug Bridge)

```bash
# Ver dispositivos conectados
adb devices

# Instalar APK manualmente
adb install build/app/outputs/flutter-apk/app-release.apk

# Reinstalar APK
adb install -r build/app/outputs/flutter-apk/app-release.apk

# Desinstalar app
adb uninstall com.example.app_pasajero

# Logs de Android
adb logcat

# Logs filtrados
adb logcat | grep "flutter"
adb logcat | grep "app_pasajero"

# Limpiar logs
adb logcat -c

# Info del dispositivo
adb shell getprop ro.build.version.release  # Versión Android
adb shell getprop ro.product.model          # Modelo

# Abrir activity específica
adb shell am start -n com.example.app_pasajero/.MainActivity
```

### Gradle

```bash
# Entrar a carpeta Android
cd android

# Build debug
./gradlew assembleDebug

# Build release
./gradlew assembleRelease

# Limpiar
./gradlew clean

# Ver tareas disponibles
./gradlew tasks

# Build con stack trace
./gradlew assembleRelease --stacktrace

# Información de dependencias
./gradlew app:dependencies

# Salir de carpeta Android
cd ..
```

---

## 🔒 FIRMA Y KEYSTORE

### Generar Keystore

```bash
# Generar keystore para release
keytool -genkey -v -keystore ~/upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload

# Ver información del keystore
keytool -list -v -keystore ~/upload-keystore.jks

# Ver SHA-1 y SHA-256 (para Firebase, etc)
keytool -list -v -keystore ~/upload-keystore.jks \
  -alias upload -storepass [PASSWORD]

# Cambiar contraseña del keystore
keytool -storepasswd -keystore ~/upload-keystore.jks
```

---

## 🔄 GIT ÚTILES

### Control de Versiones

```bash
# Estado
git status

# Ver cambios
git diff

# Agregar cambios
git add .
git add lib/

# Commit
git commit -m "Mensaje descriptivo"

# Ver historial
git log --oneline
git log --graph --oneline --all

# Crear tag de versión
git tag -a v1.0.0 -m "Versión 1.0.0"
git push origin v1.0.0

# Ver tags
git tag -l

# Revertir cambios no commiteados
git checkout .
git checkout -- lib/main.dart

# Deshacer último commit (mantener cambios)
git reset --soft HEAD~1

# Stash (guardar cambios temporalmente)
git stash
git stash pop
```

---

## 🔥 FIREBASE (Si se implementa)

### Firebase CLI

```bash
# Instalar Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Inicializar proyecto
firebase init

# Desplegar
firebase deploy

# Ver proyectos
firebase projects:list

# Seleccionar proyecto
firebase use <project-id>

# Ver configuración
firebase apps:list
```

### FlutterFire CLI

```bash
# Instalar
dart pub global activate flutterfire_cli

# Configurar Firebase
flutterfire configure

# Ver configuración
flutterfire list
```

---

## 📊 RENDIMIENTO

### Análisis de Tamaño

```bash
# Analizar tamaño del APK
flutter build apk --release --analyze-size

# Generar árbol de tamaño
flutter build apk --release --target-platform android-arm64 \
  --analyze-size --code-size-directory=./size_analysis
```

### Profiling

```bash
# Build con profiling
flutter run --profile

# Trace de inicio
flutter run --trace-startup

# Compilar con símbolos para profiling
flutter build apk --profile
```

---

## 🗂️ ORGANIZACIÓN

### Estructura de Directorios

```bash
# Ver árbol del proyecto
tree lib/ -L 2

# Contar líneas de código
find lib/ -name "*.dart" | xargs wc -l

# Buscar en código
grep -r "NFCService" lib/

# Buscar archivos por nombre
find . -name "*_screen.dart"

# Buscar TODO comments
grep -rn "TODO" lib/
```

---

## 🛠️ SOLUCIÓN DE PROBLEMAS COMUNES

### Flutter Doctor Issues

```bash
# Android licenses
flutter doctor --android-licenses

# Reinstalar Flutter
rm -rf ~/.flutter
git clone https://github.com/flutter/flutter.git ~/.flutter
flutter doctor

# Actualizar Flutter
flutter upgrade --force
```

### Problemas de Gradle

```bash
# Limpiar Gradle cache
cd android
./gradlew clean
rm -rf ~/.gradle/caches/
cd ..
flutter clean
flutter pub get
```

### Problemas de Dependencias

```bash
# Reparar cache de pub
flutter pub cache repair

# Forzar actualización
rm pubspec.lock
flutter pub get

# Verificar conflictos
flutter pub deps
```

### Problemas de Build

```bash
# Limpieza profunda
flutter clean
cd android
./gradlew clean
cd ..
rm -rf build/
rm -rf android/app/build/
flutter pub get
flutter run
```

---

## 📋 CHECKLIST PRE-RELEASE

```bash
# 1. Limpiar proyecto
flutter clean

# 2. Actualizar dependencias
flutter pub upgrade

# 3. Analizar código
flutter analyze

# 4. Formatear código
dart format -o write .

# 5. Ejecutar tests
flutter test

# 6. Verificar versión en pubspec.yaml
# version: 1.0.0+1

# 7. Build de release
flutter build apk --release

# 8. Probar APK en dispositivo
adb install build/app/outputs/flutter-apk/app-release.apk

# 9. Verificar funcionalidad completa
# 10. Crear tag en git
git tag -a v1.0.0 -m "Release 1.0.0"
```

---

## 🆘 AYUDA RÁPIDA

```bash
# Ayuda de Flutter
flutter help
flutter build --help
flutter run --help

# Ayuda de comandos específicos
flutter doctor --help
flutter test --help

# Documentación en línea
flutter docs

# Ver keybindings durante ejecución
# Presionar 'h' en la terminal
```

---

## 🔗 ENLACES ÚTILES

### Documentación
- Flutter: https://docs.flutter.dev
- Dart: https://dart.dev
- pub.dev: https://pub.dev

### Comandos
```bash
# Abrir documentación local
flutter docs

# Abrir pub.dev
open https://pub.dev

# Abrir API docs
open https://api.flutter.dev
```

---

## 📝 NOTAS

- Todos los comandos asumen que estás en la raíz del proyecto `app_pasajero/`
- Para Windows, usa backslash `\` en lugar de forward slash `/` en rutas
- En Windows PowerShell, algunos comandos pueden necesitar ajustes
- Los comandos `./gradlew` en Windows son `gradlew.bat`

---

**Última actualización:** Octubre 2025  
**Proyecto:** app_pasajero v1.0.0+1  

---

## 💡 TIP: Crear Alias (Opcional)

Para hacer tu vida más fácil, agrega estos alias a tu `.bashrc`, `.zshrc` o `.bash_profile`:

```bash
# Alias de Flutter
alias fr="flutter run"
alias fb="flutter build apk --release"
alias fc="flutter clean"
alias ft="flutter test"
alias fa="flutter analyze"
alias fpg="flutter pub get"
alias fpu="flutter pub upgrade"

# Alias de ADB
alias adblog="adb logcat | grep -i flutter"
alias adbclear="adb logcat -c"
alias adbinstall="adb install -r"

# Alias de Git
alias gs="git status"
alias ga="git add ."
alias gc="git commit -m"
alias gp="git push"
alias gl="git log --oneline"
```

Luego recarga tu shell:
```bash
source ~/.bashrc  # o ~/.zshrc
```

