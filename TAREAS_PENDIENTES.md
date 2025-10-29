# ✅ TAREAS PENDIENTES - App Pasajero

---

## 🚨 CRÍTICO - Funcionalidad Bloqueante

### 1. ⚠️ Implementar CardService.kt
**Prioridad:** 🔴 ALTA  
**Estado:** ❌ No iniciado  
**Bloqueante:** Sí - La funcionalidad principal de pago NFC no funciona

**Descripción:**  
El servicio HCE está declarado en `AndroidManifest.xml` pero el archivo Kotlin no existe.

**Ubicación:**  
`android/app/src/main/kotlin/com/example/app_pasajero/CardService.kt`

**Implementación necesaria:**
```kotlin
package com.example.app_pasajero

import android.nfc.cardemulation.HostApduService
import android.os.Bundle
import io.flutter.Log

class CardService : HostApduService() {
    
    companion object {
        private const val TAG = "CardService"
        var payloadData: String = ""
    }

    override fun processCommandApdu(commandApdu: ByteArray?, extras: Bundle?): ByteArray {
        // Implementar lógica APDU
        // Retornar datos de pago cuando el lector solicite
        return payloadData.toByteArray()
    }

    override fun onDeactivated(reason: Int) {
        Log.d(TAG, "HCE desactivado: $reason")
    }
}
```

**Esfuerzo estimado:** 2-4 horas  
**Requiere:** Conocimiento de NFC APDU, Kotlin, Android Services

---

### 2. ⚠️ Crear archivo apduservice.xml
**Prioridad:** 🔴 ALTA  
**Estado:** ❌ No iniciado  
**Bloqueante:** Sí - Requerido por CardService

**Ubicación:**  
`android/app/src/main/res/xml/apduservice.xml`

**Contenido necesario:**
```xml
<host-apdu-service 
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/service_name"
    android:requireDeviceUnlock="false">
    
    <aid-group 
        android:description="@string/aid_group_name"
        android:category="other">
        <!-- AID personalizado para la app -->
        <aid-filter android:name="F0394148148100"/>
    </aid-group>
</host-apdu-service>
```

**También crear en `res/values/strings.xml`:**
```xml
<string name="service_name">Servicio de Pago Pasajero</string>
<string name="aid_group_name">Grupo de pago de transporte</string>
```

**Esfuerzo estimado:** 30 minutos  

---

### 3. ⚠️ Conectar HceBridge con CardService
**Prioridad:** 🔴 ALTA  
**Estado:** ❌ No iniciado  
**Bloqueante:** Depende de tareas 1 y 2

**Descripción:**  
El `HceBridge.dart` llama un MethodChannel pero no hay implementación nativa.

**Archivo a modificar:**  
`android/app/src/main/kotlin/com/example/app_pasajero/MainActivity.kt`

**Implementación necesaria:**
```kotlin
package com.example.app_pasajero

import io.flutter.embedding.android.FlutterActivity
import io.flutter.embedding.engine.FlutterEngine
import io.flutter.plugin.common.MethodChannel

class MainActivity: FlutterActivity() {
    private val CHANNEL = "com.yourdomain.hce"

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)
        
        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, CHANNEL)
            .setMethodCallHandler { call, result ->
                when (call.method) {
                    "setPayload" -> {
                        val payload = call.argument<String>("payload")
                        if (payload != null) {
                            CardService.payloadData = payload
                            result.success(true)
                        } else {
                            result.success(false)
                        }
                    }
                    else -> result.notImplemented()
                }
            }
    }
}
```

**Esfuerzo estimado:** 1-2 horas  

---

## 🔧 ALTA PRIORIDAD - Configuración

### 4. 🟠 Cambiar Application ID
**Prioridad:** 🟠 ALTA  
**Estado:** ❌ No iniciado  
**Bloqueante:** Para producción

**Cambiar en:**
- `android/app/build.gradle` → `applicationId`
- `hce_bridge.dart` → Channel name si incluye dominio

**De:** `com.example.app_pasajero`  
**A:** `com.tuempresa.app_pasajero` o dominio real

---

### 5. 🟠 Configurar Firma para Release
**Prioridad:** 🟠 ALTA  
**Estado:** ❌ No iniciado  
**Bloqueante:** Para publicar en Play Store

**Pasos:**
1. Generar keystore:
```bash
keytool -genkey -v -keystore ~/upload-keystore.jks \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -alias upload
```

2. Crear `android/key.properties`
3. Modificar `android/app/build.gradle`
4. Probar firma: `flutter build apk --release`

**Documentación:** https://docs.flutter.dev/deployment/android#signing-the-app

**Esfuerzo estimado:** 1 hora  

---

## 🎨 MEDIA PRIORIDAD - Funcionalidades

### 6. 🟡 Implementar Historial de Transacciones
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Descripción:**  
`LocalStorage` ya tiene métodos para guardar transacciones, pero no hay UI.

**Tareas:**
- Crear `HistorialScreen.dart`
- Agregar botón en `HomeScreen`
- Mostrar lista de transacciones
- Agregar filtros por fecha

**Esfuerzo estimado:** 3-4 horas  

---

### 7. 🟡 Agregar Validación de Monto Variable
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Descripción:**  
Actualmente el pago es fijo (S/1.00). Permitir montos variables.

**Cambios necesarios:**
- `PagarScreen`: Agregar input para monto
- Validación de saldo
- Actualizar formato JSON

**Esfuerzo estimado:** 2-3 horas  

---

### 8. 🟡 Implementar Sistema de Autenticación
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Opciones:**
- PIN local
- Biometría (huella/face)
- Auth con backend

**Dependencias adicionales:**
```yaml
local_auth: ^2.1.7  # Para biometría
```

**Esfuerzo estimado:** 4-6 horas  

---

### 9. 🟡 Conectar con Backend (API REST)
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Descripción:**  
Actualmente todo es local. Implementar sincronización con servidor.

**Dependencias necesarias:**
```yaml
http: ^1.1.0
dio: ^5.3.3  # Alternativa más robusta
```

**Endpoints sugeridos:**
```
POST /api/auth/login
POST /api/wallet/recharge
POST /api/wallet/payment
GET  /api/wallet/balance
GET  /api/wallet/transactions
```

**Esfuerzo estimado:** 8-12 horas  

---

## 🔒 SEGURIDAD

### 10. 🟠 Cifrar Datos Locales (Hive)
**Prioridad:** 🟠 ALTA  
**Estado:** ❌ No iniciado  

**Descripción:**  
Actualmente el saldo se guarda en texto plano.

**Implementación:**
```dart
import 'package:hive/hive.dart';
import 'package:hive_flutter/hive_flutter.dart';

// Generar clave de cifrado
final encryptionKey = Hive.generateSecureKey();

// Abrir box cifrado
await Hive.openBox('walletBox', 
  encryptionCipher: HiveAesCipher(encryptionKey)
);
```

**Almacenar clave de forma segura:**
```yaml
flutter_secure_storage: ^9.0.0
```

**Esfuerzo estimado:** 2-3 horas  

---

### 11. 🟠 Implementar Validación de Integridad
**Prioridad:** 🟠 ALTA  
**Estado:** ❌ No iniciado  

**Descripción:**  
Validar que los datos de pago no fueron alterados.

**Técnicas:**
- HMAC de los datos JSON
- Firma digital con clave privada
- Timestamp verification

**Esfuerzo estimado:** 3-4 horas  

---

### 12. 🟡 Agregar Detección de Root/Jailbreak
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Dependencia:**
```yaml
flutter_jailbreak_detection: ^1.10.0
```

**Acción:** Bloquear o advertir en dispositivos rooteados.

**Esfuerzo estimado:** 2 horas  

---

## 🧪 TESTING

### 13. 🟡 Escribir Tests Unitarios
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Archivos a crear:**
```
test/
├── services/
│   ├── local_storage_test.dart
│   └── nfc_service_test.dart
├── screens/
│   ├── home_screen_test.dart
│   ├── recarga_screen_test.dart
│   └── pagar_screen_test.dart
└── models/
    └── transaction_test.dart
```

**Objetivo:** >80% cobertura

**Esfuerzo estimado:** 6-8 horas  

---

### 14. 🟡 Tests de Integración
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Crear:**
```
integration_test/
└── app_test.dart
```

**Flujos a probar:**
- Flujo completo de recarga
- Flujo completo de pago
- Persistencia de datos

**Esfuerzo estimado:** 4-6 horas  

---

### 15. 🟢 Tests en Dispositivos Reales
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Probar en:**
- ✅ Dispositivo con NFC
- ✅ Dispositivo sin NFC (manejo de errores)
- ✅ Diferentes versiones de Android
- ✅ Diferentes fabricantes (Samsung, Xiaomi, etc)

**Esfuerzo estimado:** Variable  

---

## 🎨 UI/UX

### 16. 🟢 Mejorar Diseño Visual
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Mejoras sugeridas:**
- Tema dark mode
- Animaciones de transiciones
- Splash screen personalizado
- Iconos personalizados
- Gradientes y sombras

**Esfuerzo estimado:** 6-8 horas  

---

### 17. 🟢 Agregar Internacionalización (i18n)
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Idiomas sugeridos:**
- Español (actual)
- Inglés
- Quechua (opcional, según región)

**Dependencias:**
```yaml
flutter_localizations:
  sdk: flutter
intl: ^0.18.1
```

**Esfuerzo estimado:** 4-5 horas  

---

### 18. 🟢 Mejorar Feedback Visual
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Agregar:**
- Animaciones de carga
- Sonidos de confirmación
- Vibración en pago exitoso
- Diálogos más informativos

**Esfuerzo estimado:** 3-4 horas  

---

## 📱 FUNCIONALIDADES AVANZADAS

### 19. 🟢 Modo Offline Robusto
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Descripción:**
- Cola de sincronización cuando vuelve conexión
- Indicador de estado online/offline
- Resolución de conflictos

**Esfuerzo estimado:** 6-8 horas  

---

### 20. 🟢 Notificaciones Push
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Casos de uso:**
- Confirmación de recarga
- Recordatorio de saldo bajo
- Promociones

**Dependencias:**
```yaml
firebase_messaging: ^14.7.6
```

**Esfuerzo estimado:** 4-6 horas  

---

### 21. 🟢 Estadísticas de Uso
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Métricas:**
- Gasto promedio diario/semanal/mensual
- Frecuencia de uso
- Rutas más usadas (si se integra GPS)
- Gráficas de gastos

**Dependencias:**
```yaml
fl_chart: ^0.64.0
```

**Esfuerzo estimado:** 6-8 horas  

---

## 📚 DOCUMENTACIÓN

### 22. 🟡 Documentar Código con DartDoc
**Prioridad:** 🟡 MEDIA  
**Estado:** ⚠️ Parcial  

**Generar documentación:**
```bash
dart doc .
```

**Agregar comentarios a:**
- Todas las clases públicas
- Todos los métodos públicos
- Parámetros complejos

**Esfuerzo estimado:** 3-4 horas  

---

### 23. 🟢 Crear Video Tutorial
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Contenido:**
- Cómo instalar
- Cómo usar la app
- Cómo configurar para desarrollo

**Esfuerzo estimado:** 3-4 horas  

---

### 24. 🟢 Wiki del Proyecto
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Secciones:**
- Arquitectura detallada
- Flujos de datos
- Guía de contribución
- FAQ

**Esfuerzo estimado:** 4-6 horas  

---

## 🚀 DESPLIEGUE

### 25. 🟠 Configurar CI/CD
**Prioridad:** 🟠 ALTA  
**Estado:** ❌ No iniciado  

**Plataformas sugeridas:**
- GitHub Actions
- GitLab CI
- Codemagic

**Pipeline:**
```yaml
1. Análisis de código (flutter analyze)
2. Tests (flutter test)
3. Build (flutter build apk)
4. Tests de integración
5. Despliegue a Firebase App Distribution
6. (Opcional) Play Store con fastlane
```

**Esfuerzo estimado:** 4-6 horas  

---

### 26. 🟡 Publicar en Play Store
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Requisitos:**
- ✅ Keystore configurado
- ✅ Application ID único
- ✅ Iconos en todos los tamaños
- ✅ Screenshots
- ✅ Descripción de la app
- ✅ Política de privacidad

**Esfuerzo estimado:** 6-8 horas (primera vez)  

---

### 27. 🟢 Configurar Beta Testing
**Prioridad:** 🟢 BAJA  
**Estado:** ❌ No iniciado  

**Opciones:**
- Firebase App Distribution
- Google Play Console (closed testing)
- TestFlight (para iOS futuro)

**Esfuerzo estimado:** 2-3 horas  

---

## 📊 MÉTRICAS Y ANALYTICS

### 28. 🟡 Integrar Analytics
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Dependencias:**
```yaml
firebase_analytics: ^10.7.4
```

**Eventos a trackear:**
- app_open
- recharge_completed
- payment_attempt
- payment_success
- payment_failed

**Esfuerzo estimado:** 3-4 horas  

---

### 29. 🟡 Integrar Crash Reporting
**Prioridad:** 🟡 MEDIA  
**Estado:** ❌ No iniciado  

**Dependencias:**
```yaml
firebase_crashlytics: ^3.4.8
```

**Configuración:**
```dart
FlutterError.onError = FirebaseCrashlytics.instance.recordFlutterFatalError;
```

**Esfuerzo estimado:** 2-3 horas  

---

## 🔄 MANTENIMIENTO

### 30. 🟢 Actualizar Dependencias
**Prioridad:** 🟢 BAJA (Recurrente)  
**Estado:** ⏳ Periódico  

**Frecuencia sugerida:** Mensual

**Comando:**
```bash
flutter pub outdated
flutter pub upgrade --major-versions
```

**Esfuerzo estimado:** 1-2 horas/mes  

---

### 31. 🟢 Revisar Lints y Warnings
**Prioridad:** 🟢 BAJA  
**Estado:** ⚠️ Hay warnings  

**Comando:**
```bash
flutter analyze
```

**Acción:** Resolver todos los warnings actuales

**Esfuerzo estimado:** 1-2 horas  

---

## 📅 ROADMAP SUGERIDO

### Fase 1: MVP Funcional (Semana 1-2)
- ✅ [Tarea 1] CardService.kt
- ✅ [Tarea 2] apduservice.xml
- ✅ [Tarea 3] Conectar HceBridge
- ✅ [Tarea 4] Cambiar Application ID
- ✅ [Tarea 5] Configurar firma

### Fase 2: Seguridad Básica (Semana 3)
- ✅ [Tarea 10] Cifrar datos locales
- ✅ [Tarea 11] Validación de integridad
- ✅ [Tarea 13] Tests unitarios básicos

### Fase 3: Features Esenciales (Semana 4-5)
- ✅ [Tarea 6] Historial de transacciones
- ✅ [Tarea 7] Montos variables
- ✅ [Tarea 9] Backend API

### Fase 4: Polish y Testing (Semana 6)
- ✅ [Tarea 14] Tests de integración
- ✅ [Tarea 15] Tests en dispositivos
- ✅ [Tarea 16] Mejoras UI

### Fase 5: Lanzamiento (Semana 7-8)
- ✅ [Tarea 25] CI/CD
- ✅ [Tarea 26] Play Store
- ✅ [Tarea 28] Analytics
- ✅ [Tarea 29] Crash reporting

---

## 📊 RESUMEN DE PRIORIDADES

| Prioridad | Total | Completadas | Pendientes |
|-----------|-------|-------------|------------|
| 🔴 CRÍTICA | 3 | 0 | 3 |
| 🟠 ALTA | 5 | 0 | 5 |
| 🟡 MEDIA | 11 | 0 | 11 |
| 🟢 BAJA | 12 | 0 | 12 |
| **TOTAL** | **31** | **0** | **31** |

---

## 🎯 PRÓXIMOS PASOS INMEDIATOS

### Esta Semana
1. Implementar CardService.kt
2. Crear apduservice.xml
3. Conectar HceBridge
4. **Probar pago NFC en dispositivo real**

### Siguiente Sprint
5. Cifrar datos locales
6. Agregar historial de transacciones
7. Configurar firma para release

---

**Última actualización:** Octubre 2025  
**Versión del documento:** 1.0  
**Mantenedor:** [Tu nombre]

---

## 💡 NOTAS

- Este documento debe actualizarse regularmente
- Marcar tareas completadas con ✅
- Agregar nuevas tareas según sea necesario
- Revisar prioridades en reuniones de sprint

