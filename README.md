# 📱 App Pasajero - Sistema de Pago NFC

Aplicación móvil Flutter para pagos de pasajes mediante tecnología NFC (Near Field Communication) con emulación de tarjeta HCE (Host Card Emulation).

---

## 📋 Índice

- [Información General](#-información-general)
- [Versiones del Proyecto](#-versiones-del-proyecto)
- [Dependencias](#-dependencias)
- [Arquitectura](#-arquitectura)
- [Funcionalidades](#-funcionalidades)
- [Requisitos del Sistema](#-requisitos-del-sistema)
- [Instalación](#-instalación)
- [Configuración](#-configuración)
- [Uso de la Aplicación](#-uso-de-la-aplicación)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Tecnologías Implementadas](#-tecnologías-implementadas)
- [Configuración Android](#-configuración-android)
- [Problemas Conocidos](#-problemas-conocidos)

---

## 📌 Información General

**Nombre del Proyecto:** app_pasajero  
**Versión de la App:** 1.0.0+1  
**Plataforma Principal:** Android (con soporte NFC)  
**Descripción:** Sistema de monedero digital para pagos de pasajes mediante NFC utilizando emulación de tarjeta (HCE). Permite recargas locales y pagos sin contacto.

---

## 🔢 Versiones del Proyecto

### Framework y Lenguaje

| Componente | Versión | Notas |
|------------|---------|-------|
| **Flutter SDK** | >= 3.27.0 | Versión mínima requerida |
| **Dart SDK** | ^3.6.1 | Compatible hasta <4.0.0 |
| **Application Version** | 1.0.0+1 | versionName: 1.0.0, versionCode: 1 |

### Android

| Componente | Versión |
|------------|---------|
| **compileSdk** | Definido por Flutter |
| **minSdk** | Definido por Flutter (típicamente 21+) |
| **targetSdk** | Definido por Flutter |
| **Gradle JVM** | Java 1.8 (JavaVersion.VERSION_1_8) |
| **Kotlin Target** | JVM 1.8 |
| **Android Gradle Plugin** | dev.flutter.flutter-gradle-plugin |
| **Application ID** | com.example.app_pasajero |

### Gradle

```properties
org.gradle.jvmargs=-Xmx4G -XX:MaxMetaspaceSize=2G
android.useAndroidX=true
android.enableJetifier=true
```

---

## 📦 Dependencias

### Dependencias Principales

| Paquete | Versión | Función |
|---------|---------|---------|
| **flutter** | SDK | Framework base |
| **nfc_manager** | ^3.3.0 → 3.5.0 | Gestión de NFC (lectura/escritura NDEF) |
| **hive** | ^2.2.3 | Base de datos NoSQL local |
| **hive_flutter** | ^1.1.0 | Integración de Hive con Flutter |
| **path_provider** | ^2.1.3 → 2.1.5 | Acceso a directorios del sistema |
| **crypto** | ^3.0.3 → 3.0.6 | Funciones criptográficas |
| **uuid** | ^4.4.0 → 4.5.1 | Generación de identificadores únicos |
| **cupertino_icons** | ^1.0.8 | Iconos estilo iOS |

### Dependencias de Desarrollo

| Paquete | Versión | Función |
|---------|---------|---------|
| **flutter_test** | SDK | Testing framework |
| **flutter_lints** | ^5.0.0 | Reglas de análisis de código |

### Dependencias Transitivas Clave

| Paquete | Versión | Origen |
|---------|---------|---------|
| **ffi** | 2.1.3 | path_provider |
| **path_provider_android** | 2.2.17 | path_provider |
| **plugin_platform_interface** | 2.1.8 | nfc_manager |
| **fixnum** | 1.1.1 | nfc_manager |
| **sprintf** | 7.0.0 | nfc_manager |

---

## 🏗️ Arquitectura

### Patrón de Diseño

La aplicación sigue una arquitectura por capas:

```
┌─────────────────────────────────────┐
│         CAPA DE PRESENTACIÓN        │
│      (Screens / UI Widgets)         │
├─────────────────────────────────────┤
│         CAPA DE SERVICIOS           │
│   (NFCService, LocalStorage, HCE)   │
├─────────────────────────────────────┤
│         CAPA DE DATOS               │
│        (Hive Local DB)              │
└─────────────────────────────────────┘
```

### Componentes Principales

1. **Pantallas (Screens)**
   - `HomeScreen`: Pantalla principal con saldo y navegación
   - `RecargaScreen`: Interfaz para recargar saldo
   - `PagarScreen`: Interfaz para realizar pagos NFC

2. **Servicios (Services)**
   - `NFCService`: Manejo de lectura/escritura NFC (modo NDEF)
   - `LocalStorage`: Gestión de almacenamiento local con Hive
   - `HceBridge`: Puente de comunicación con servicio HCE nativo

3. **Almacenamiento**
   - Box `walletBox`: Almacena saldo y transacciones

---

## ✨ Funcionalidades

### 1. Monedero Digital Local
- 💰 Visualización de saldo en tiempo real
- 🔄 Actualización reactiva mediante `ValueListenableBuilder`
- 💾 Persistencia de datos con Hive

### 2. Sistema de Recarga
- ➕ Recarga de S/1.00, S/5.00, S/10.00
- ✅ Confirmación visual con SnackBar
- 🔙 Retorno automático a pantalla principal

### 3. Pagos NFC
- 📱 Pago fijo de S/1.00 por pasaje
- 🔐 Validación de saldo suficiente
- 📡 Transmisión de datos JSON vía HCE
- 🆔 Generación de UUID único por transacción
- ⏰ Timestamp UTC en formato ISO 8601

### 4. Formato de Pago

```json
{
  "f": "pasajero_001",          // ID del pasajero
  "t": "2025-10-29T12:34:56Z",  // Timestamp UTC
  "a": 100,                      // Monto en centavos (100 = S/1.00)
  "id": "uuid-v4-here"           // ID único de transacción
}
```

---

## 💻 Requisitos del Sistema

### Para Desarrollo

- **Sistema Operativo:** Windows 10/11, macOS, Linux
- **Flutter SDK:** >= 3.27.0
- **Dart SDK:** >= 3.6.1
- **Android Studio** o **VS Code** con extensiones de Flutter
- **Java JDK:** 8 o superior
- **Git:** Para control de versiones

### Para Dispositivo Móvil

- **Android:** Versión mínima API 21+ (Android 5.0 Lollipop)
- **Hardware NFC:** Requerido obligatoriamente
- **HCE Support:** Android 4.4+ (KitKat)
- **Espacio:** ~50 MB mínimo

---

## 🚀 Instalación

### 1. Clonar el Repositorio

```bash
git clone <url-del-repositorio>
cd app_pasajero/app_pasajero
```

### 2. Instalar Dependencias

```bash
flutter pub get
```

### 3. Verificar Configuración

```bash
flutter doctor
```

### 4. Configurar Android

Editar `android/app/build.gradle` si es necesario para cambiar:
- `applicationId`
- Versiones de SDK
- Configuración de firma

### 5. Compilar y Ejecutar

**Modo Debug:**
```bash
flutter run
```

**Modo Release:**
```bash
flutter build apk --release
```

El APK se generará en:
```
build/app/outputs/flutter-apk/app-release.apk
```

---

## ⚙️ Configuración

### 1. Configuración de NFC

El archivo `AndroidManifest.xml` ya incluye los permisos necesarios:

```xml
<uses-permission android:name="android.permission.NFC" />
<uses-feature android:name="android.hardware.nfc" android:required="true" />
```

### 2. Servicio HCE

El servicio de emulación de tarjeta está configurado en:
```xml
<service android:name=".CardService"
         android:exported="true"
         android:permission="android.permission.BIND_NFC_SERVICE">
    <intent-filter>
        <action android:name="android.nfc.cardemulation.action.HOST_APDU_SERVICE" />
    </intent-filter>
    <meta-data android:name="android.nfc.cardemulation.host_apdu_service"
               android:resource="@xml/apduservice" />
</service>
```

### 3. Cambiar ID de Aplicación

En `android/app/build.gradle`:
```gradle
defaultConfig {
    applicationId = "com.tuempresa.app_pasajero"
    ...
}
```

### 4. Configurar Firma (Para Producción)

Crear archivo `android/key.properties`:
```properties
storePassword=<tu-password>
keyPassword=<tu-password>
keyAlias=<tu-alias>
storeFile=<ruta-al-keystore>
```

---

## 📖 Uso de la Aplicación

### Flujo de Usuario

1. **Inicio**
   - Abrir la app
   - Ver saldo actual (inicialmente S/0.00)

2. **Recargar Saldo**
   - Tocar "Recargar saldo"
   - Seleccionar monto (S/1, S/5, S/10)
   - Ver confirmación
   - Retorno automático

3. **Realizar Pago**
   - Tocar "Pagar pasaje (S/1.00)"
   - Esperar preparación de pago
   - Acercar dispositivo al lector del cobrador
   - Ver confirmación de descuento

---

## 📂 Estructura del Proyecto

```
app_pasajero/
├── android/                      # Configuración Android
│   ├── app/
│   │   ├── src/main/
│   │   │   ├── AndroidManifest.xml
│   │   │   ├── kotlin/          # Código nativo (CardService)
│   │   │   └── res/             # Recursos Android
│   │   └── build.gradle         # Configuración Gradle de app
│   └── build.gradle             # Configuración Gradle raíz
│
├── ios/                         # Configuración iOS (no implementado NFC)
│
├── lib/                         # Código Dart/Flutter
│   ├── main.dart               # Punto de entrada
│   ├── hce_bridge.dart         # Puente con código nativo
│   ├── screens/
│   │   ├── home_screen.dart    # Pantalla principal
│   │   ├── recarga_screen.dart # Pantalla de recarga
│   │   └── pagar_screen.dart   # Pantalla de pago
│   └── services/
│       ├── nfc_service.dart    # Servicio NFC (NDEF)
│       └── local_storage.dart  # Servicio de almacenamiento
│
├── test/                        # Tests unitarios
├── pubspec.yaml                # Dependencias y configuración
└── README.md                   # Este archivo
```

---

## 🛠️ Tecnologías Implementadas

### NFC (Near Field Communication)

**Dos Modos Implementados:**

1. **Modo NDEF (NFCService)**
   - Lectura/escritura de etiquetas NFC
   - Formato JSON en registros de texto
   - Uso: Opcional para backup o transferencias directas

2. **Modo HCE (HceBridge + CardService)**
   - Emulación de tarjeta sin chip físico
   - Comunicación APDU con lectores POS
   - Uso: Pago principal en terminales de transporte

### Almacenamiento Local (Hive)

- Base de datos NoSQL embebida
- Alto rendimiento
- Sin necesidad de SQL
- Reactivo con `ValueListenableBuilder`

**Datos Almacenados:**
- `saldo`: Double
- `transacciones`: List<Map> (preparado, no implementado en UI)

---

## 🔧 Configuración Android

### Versiones Compiladas

La aplicación usa las versiones de SDK definidas por Flutter:

```gradle
android {
    namespace = "com.example.app_pasajero"
    compileSdk = flutter.compileSdkVersion
    ndkVersion = flutter.ndkVersion
    
    defaultConfig {
        minSdk = flutter.minSdkVersion
        targetSdk = flutter.targetSdkVersion
        versionCode = flutter.versionCode  // 1
        versionName = flutter.versionName  // "1.0.0"
    }
}
```

### Valores Típicos de Flutter

| SDK | Versión Típica |
|-----|----------------|
| compileSdk | 34 (Android 14) |
| minSdk | 21 (Android 5.0) |
| targetSdk | 34 (Android 14) |

### Características Habilitadas

- ✅ AndroidX
- ✅ Jetifier (compatibilidad de librerías)
- ✅ Permisos NFC
- ✅ Servicio HCE exportado

---

## ⚠️ Problemas Conocidos

### 1. Servicio HCE No Implementado

**Estado Actual:** El archivo `CardService.kt` está referenciado en el Manifest pero no existe en el código.

**Solución Temporal:** El `HceBridge` retorna `false` al fallar.

**Para Implementar:** Crear `android/app/src/main/kotlin/com/example/app_pasajero/CardService.kt`

### 2. Archivo APDU Service

**Falta:** `android/app/src/main/res/xml/apduservice.xml`

**Contenido Necesario:**
```xml
<host-apdu-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/service_name"
    android:requireDeviceUnlock="false">
    <aid-group android:description="@string/aid_group_name"
        android:category="other">
        <aid-filter android:name="F0394148148100"/>
    </aid-group>
</host-apdu-service>
```

### 3. NFCService sin Uso

El `NFCService` implementa NDEF pero no se usa en la UI actual. Solo se usa `HceBridge`.

### 4. ApplicationId de Desarrollo

El ID actual `com.example.app_pasajero` debe cambiarse para producción.

### 5. Firma Debug

La configuración de release usa firma debug. Configurar keystore para producción.

---

## 📝 Notas de Versión

### v1.0.0+1 (Actual)

**Características:**
- ✅ Monedero local con Hive
- ✅ Sistema de recarga (S/1, S/5, S/10)
- ✅ Interfaz de pago con validación
- ✅ Generación de payload JSON
- ✅ Puente HCE (estructura básica)
- ✅ Servicio NFC NDEF (implementado, no usado)

**Pendiente:**
- ⏳ Implementación completa de CardService.kt
- ⏳ Archivo apduservice.xml
- ⏳ Historial de transacciones en UI
- ⏳ Tests unitarios
- ⏳ Configuración de firma para release

---

## 🔐 Seguridad

### Consideraciones Actuales

⚠️ **Advertencia:** Esta es una versión de desarrollo.

**Vulnerabilidades Conocidas:**
- Saldo almacenado localmente sin cifrado
- No hay validación del servidor
- Sin autenticación de usuario
- Sin protección contra clonación de datos

**Recomendaciones para Producción:**
1. Implementar backend con API REST
2. Cifrar datos sensibles en Hive
3. Implementar autenticación (JWT, OAuth)
4. Validar transacciones en servidor
5. Implementar firmas digitales
6. Añadir logs de auditoría

---

## 📞 Soporte y Contribución

### Reportar Problemas

Para reportar bugs o sugerir mejoras, crear un issue con:
- Descripción del problema
- Pasos para reproducir
- Versión de Flutter/Dart
- Modelo de dispositivo Android
- Logs relevantes

### Contribuir

1. Fork del proyecto
2. Crear rama feature (`git checkout -b feature/nueva-funcionalidad`)
3. Commit de cambios (`git commit -m 'Añadir nueva funcionalidad'`)
4. Push a la rama (`git push origin feature/nueva-funcionalidad`)
5. Crear Pull Request

---

## 📄 Licencia

[Especificar licencia del proyecto]

---

## 👥 Autores

[Especificar autores y colaboradores]

---

## 🙏 Agradecimientos

- Equipo de Flutter por el excelente framework
- Comunidad de nfc_manager por el soporte NFC
- Equipo de Hive por la base de datos local

---

**Última actualización:** Octubre 2025  
**Mantenedor:** [Tu nombre/organización]
