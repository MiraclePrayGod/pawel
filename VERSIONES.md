# 📊 RESUMEN TÉCNICO DE VERSIONES - App Pasajero

## 🎯 Versión de la Aplicación

```yaml
version: 1.0.0+1
  - versionName: 1.0.0
  - versionCode: 1
```

---

## 🔷 Framework Principal

### Flutter & Dart

```yaml
Flutter SDK: >= 3.27.0
Dart SDK: ^3.6.1 (hasta <4.0.0)
```

**Compatibilidad de Plataformas:**
- ✅ Android (Principal - con NFC)
- ⚠️ iOS (Base, sin NFC implementado)
- 🔧 Web (Base, sin NFC)
- 🔧 Windows (Base, sin NFC)
- 🔧 Linux (Base, sin NFC)
- 🔧 macOS (Base, sin NFC)

---

## 📱 Configuración Android

### Application ID
```
com.example.app_pasajero
```
⚠️ **Cambiar antes de publicar en producción**

### SDK Versions

```gradle
compileSdk: flutter.compileSdkVersion  # ~34 (Android 14)
minSdk: flutter.minSdkVersion          # ~21 (Android 5.0+)
targetSdk: flutter.targetSdkVersion    # ~34 (Android 14)
```

### Build Tools

```gradle
Java: 1.8 (VERSION_1_8)
Kotlin: JVM Target 1.8
Gradle Plugin: dev.flutter.flutter-gradle-plugin
```

### Gradle JVM Args

```properties
org.gradle.jvmargs=-Xmx4G -XX:MaxMetaspaceSize=2G -XX:+HeapDumpOnOutOfMemoryError
android.useAndroidX=true
android.enableJetifier=true
```

---

## 📦 Dependencias Principales (pubspec.yaml)

### Runtime Dependencies

| Paquete | Versión Solicitada | Versión Instalada | Descripción |
|---------|-------------------|-------------------|-------------|
| **flutter** | sdk | 0.0.0 | Framework base |
| **nfc_manager** | ^3.3.0 | **3.5.0** | ⬆️ Gestión NFC |
| **hive** | ^2.2.3 | 2.2.3 | Base de datos NoSQL |
| **hive_flutter** | ^1.1.0 | 1.1.0 | Integración Hive+Flutter |
| **path_provider** | ^2.1.3 | **2.1.5** | ⬆️ Rutas del sistema |
| **crypto** | ^3.0.3 | **3.0.6** | ⬆️ Criptografía |
| **uuid** | ^4.4.0 | **4.5.1** | ⬆️ Generador UUID |
| **cupertino_icons** | ^1.0.8 | 1.0.8 | Iconos iOS |

⬆️ = Versión actualizada por pub get

### Dev Dependencies

| Paquete | Versión Solicitada | Versión Instalada |
|---------|-------------------|-------------------|
| **flutter_test** | sdk | 0.0.0 |
| **flutter_lints** | ^5.0.0 | 5.0.0 |

---

## 🔗 Dependencias Transitivas Importantes

### De nfc_manager (3.5.0)

```yaml
fixnum: 1.1.1          # Enteros de tamaño fijo
sprintf: 7.0.0          # Formato de strings
plugin_platform_interface: 2.1.8
```

### De hive/hive_flutter

```yaml
crypto: 3.0.6           # También es directa
path_provider: 2.1.5    # También es directa
```

### De path_provider

```yaml
ffi: 2.1.3                          # Foreign Function Interface
path_provider_android: 2.2.17        # Implementación Android
path_provider_foundation: 2.4.1      # iOS/macOS
path_provider_linux: 2.2.1
path_provider_windows: 2.3.0
path_provider_platform_interface: 2.1.2
platform: 3.1.6
xdg_directories: 1.1.0              # Linux XDG
```

### Framework Core

```yaml
async: 2.11.0
collection: 1.19.0
meta: 1.15.0
material_color_utilities: 0.11.1
vector_math: 2.1.4
```

### Testing

```yaml
test_api: 0.7.3
leak_tracker: 10.0.7
leak_tracker_flutter_testing: 3.0.8
leak_tracker_testing: 3.0.1
```

---

## 🆔 Identificadores de Paquetes

### Checksums Principales (SHA-256)

```yaml
nfc_manager:3.5.0:
  sha256: f5be75e90f8f2bff3ee49fbd7ef65bdd4a86ee679c2412e71ab2846a8cff8c59

hive:2.2.3:
  sha256: 8dcf6db979d7933da8217edcec84e9df1bdb4e4edc7fc77dbd5aa74356d6d941

hive_flutter:1.1.0:
  sha256: dca1da446b1d808a51689fb5d0c6c9510c0a2ba01e22805d492c73b68e33eecc

crypto:3.0.6:
  sha256: 1e445881f28f22d6140f181e07737b22f1e099a5e1ff94b0af2f9e4a463f4855

uuid:4.5.1:
  sha256: a5be9ef6618a7ac1e964353ef476418026db906c4facdedaa299b7a2e71690ff
```

---

## 🔐 Permisos Android (AndroidManifest.xml)

### Permisos Requeridos

```xml
<uses-permission android:name="android.permission.NFC" />
```

### Features Requeridas

```xml
<uses-feature 
    android:name="android.hardware.nfc" 
    android:required="true" />
```

⚠️ **Importante:** La app NO funcionará en dispositivos sin NFC

---

## 🔧 Servicios Android Configurados

### CardService (HCE - Host Card Emulation)

```xml
<service 
    android:name=".CardService"
    android:exported="true"
    android:permission="android.permission.BIND_NFC_SERVICE">
    
    <intent-filter>
        <action android:name="android.nfc.cardemulation.action.HOST_APDU_SERVICE" />
    </intent-filter>
    
    <meta-data 
        android:name="android.nfc.cardemulation.host_apdu_service"
        android:resource="@xml/apduservice" />
</service>
```

**Estado:** ⚠️ Declarado pero NO implementado
**Requiere:** `CardService.kt` y `apduservice.xml`

---

## 📊 Compatibilidad de Versiones

### Requisitos Mínimos del Dispositivo

| Característica | Requerimiento |
|----------------|---------------|
| Android OS | >= 5.0 (API 21) |
| NFC Hardware | ✅ Obligatorio |
| HCE Support | Android 4.4+ (API 19) |
| RAM | 2 GB recomendado |
| Almacenamiento | 50 MB mínimo |

### Versiones Objetivo

| Plataforma | Versión Target |
|------------|----------------|
| Android | 14 (API 34) |
| iOS | No configurado |

---

## 📈 Comparativa de Versiones

### Actualizaciones Automáticas por pub get

```diff
Solicitado vs Instalado:

+ nfc_manager: 3.3.0 → 3.5.0 (⬆️ 2 minor versions)
+ path_provider: 2.1.3 → 2.1.5 (⬆️ 2 patch versions)
+ crypto: 3.0.3 → 3.0.6 (⬆️ 3 patch versions)
+ uuid: 4.4.0 → 4.5.1 (⬆️ 1 minor + 1 patch)
```

**Tipo de actualizaciones:** Todas son compatibles (semver)

---

## 🧪 Verificación de Compatibilidad

### Comando para Verificar Versiones

```bash
# Ver versión de Flutter
flutter --version

# Verificar doctor
flutter doctor -v

# Ver dependencias
flutter pub deps

# Buscar actualizaciones
flutter pub outdated

# Analizar conflictos
flutter pub deps --style=compact
```

### Matriz de Compatibilidad SDK

```
Dart SDK: >=3.6.1 <4.0.0
Flutter SDK: >=3.27.0
```

✅ Compatible con:
- Dart 3.6.x, 3.7.x, 3.8.x, 3.9.x, 3.x hasta 4.0
- Flutter 3.27.x, 3.28.x y superiores

---

## 🔄 Historial de Builds

### Build Actual

```
Version Code: 1
Version Name: 1.0.0
Build Number: 1
Build Type: debug/release
```

### Archivos Generados

```
APK Debug:
build/app/outputs/flutter-apk/app-debug.apk

APK Release:
build/app/outputs/flutter-apk/app-release.apk

AAB (Bundle):
build/app/outputs/bundle/release/app-release.aab
```

---

## ⚙️ Variables de Entorno Flutter

### Configuración del Build

```dart
// Definidas en build.gradle, pasadas desde Flutter
flutter.versionCode → 1
flutter.versionName → "1.0.0"
flutter.compileSdkVersion → ~34
flutter.minSdkVersion → ~21
flutter.targetSdkVersion → ~34
flutter.ndkVersion → [automático]
```

---

## 📋 Checklist de Actualización de Versiones

### Antes de Actualizar Flutter/Dart

- [ ] Verificar changelog de Flutter
- [ ] Revisar breaking changes
- [ ] Hacer backup del proyecto
- [ ] Actualizar en entorno de desarrollo primero
- [ ] Ejecutar tests

### Actualización de Dependencias

```bash
# Ver paquetes desactualizados
flutter pub outdated

# Actualizar dentro de restricciones
flutter pub upgrade

# Actualizar sin restricciones (cuidado)
flutter pub upgrade --major-versions

# Verificar funcionamiento
flutter pub get
flutter analyze
flutter test
```

### Después de Actualizar

- [ ] Verificar compilación: `flutter build apk`
- [ ] Probar en dispositivo real
- [ ] Verificar funcionalidad NFC
- [ ] Revisar logs: `flutter logs`
- [ ] Actualizar documentación

---

## 🐛 Problemas Conocidos de Versiones

### 1. nfc_manager 3.5.0

**Problema:** Versión más nueva que la solicitada  
**Impacto:** Ninguno (retrocompatible)  
**Acción:** Actualizar pubspec.yaml a `^3.5.0`

### 2. Flutter SDK >= 3.27.0

**Problema:** Versión muy reciente  
**Impacto:** Puede no estar en canales estables antiguos  
**Acción:** Usar `flutter channel stable && flutter upgrade`

### 3. Dart SDK 3.6.1

**Problema:** Requiere características recientes  
**Impacto:** Incompatibilidad con Flutter < 3.27  
**Acción:** Mantener Flutter actualizado

---

## 📝 Recomendaciones

### Para Desarrollo

```yaml
# Usar versiones flexibles en pubspec.yaml
dependencies:
  nfc_manager: ^3.5.0    # Permite 3.5.x y 3.6.x, etc
  hive: ^2.2.3           # Permite 2.2.x y 2.3.x, etc
```

### Para Producción

```yaml
# Bloquear versiones exactas con pubspec.lock
# NO modificar manualmente pubspec.lock
# Dejar que pub get lo genere
```

### Frecuencia de Actualización

- **Flutter SDK:** Cada 2-3 meses (stable releases)
- **Dependencias:** Revisar mensualmente
- **Seguridad:** Inmediatamente si hay vulnerabilidades

---

## 🔗 Referencias Útiles

### Documentación Oficial

- Flutter SDK: https://docs.flutter.dev
- Dart SDK: https://dart.dev
- pub.dev: https://pub.dev
- Android Developers: https://developer.android.com

### Paquetes Principales

- nfc_manager: https://pub.dev/packages/nfc_manager
- hive: https://pub.dev/packages/hive
- path_provider: https://pub.dev/packages/path_provider

---

**Generado:** Octubre 2025  
**Proyecto:** app_pasajero v1.0.0+1  
**Plataforma:** Flutter 3.27.0+ / Dart 3.6.1+

