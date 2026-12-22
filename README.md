# Nexo — IA local repartida entre varios teléfonos Android por WiFi

Nexo conecta varios teléfonos Android en la misma WiFi (o hotspot, **sin internet**) para que el **Jefe** use la CPU de todos los **Trabajadores** y de sí mismo con modelos **GGUF** (llama.cpp). El Jefe expone un servidor local **compatible con la API de OpenAI** en `http://127.0.0.1:8080/v1` (puerto configurable), para usar el conjunto desde Chatbox, Jan, Termux o cualquier app de chat.

- Versión 1.0.0 · Android 7.0+ (`minSdk 24`, `targetSdk 34`) · APK ~11,5 MB (librerías nativas `arm64-v8a` y `armeabi-v7a` comprimidas dentro) · sin Google Play Services ni librerías externas.
- APK firmado con keystore de depuración (válido para sideload) en **Releases**: https://github.com/Miguel36001/nexo-android/releases/latest

## Qué hace

- Descubrimiento por UDP broadcast + multicast (`47820`) sin internet; conexión manual por IP si el router aísla clientes.
- Roles **Jefe** / **Trabajador** con confirmación explícita en ambos lados.
- TCP persistente (`47821`) con compresión solo si ayuda, latencia y ancho de banda medidos, reconexión con espera creciente (1→30 s).
- Reparto **Automático** (potencia × enlace) o **Manual** (porcentaje por teléfono) guardado en preferencias.
- Envío automático del modelo GGUF a cada trabajador que no lo tenga (`47822`): reanudable, SHA-256 y barra de progreso.
- Inferencia real con **llama.cpp b4699** por JNI (CPU ARM).
- Servidor OpenAI: `POST /v1/chat/completions` (streaming SSE), `GET /v1/models`, `POST /v1/completions`; cola FIFO, registro de peticiones con el teléfono que atendió cada una.
- Servicio en primer plano con notificación persistente (Pausar/Reanudar, Detener), WakeLock y WifiLock; botón para la excepción de batería.

## Qué NO hace (importante)

- **Sin pipeline por capas**: el reparto es por **peticiones completas** (cada respuesta se genera entera en un teléfono). Varias peticiones simultáneas sí se reparten; una sola no va más rápido que el teléfono más potente. Sube "Peticiones simultáneas" (Opciones avanzadas) si quieres varios teléfonos a la vez.
- **GPU no usada**: llama.cpp va solo en CPU (se detecta Vulkan/OpenCL solo para mostrarlo y como leve bonus en el reparto).
- Sin QR, sin autenticación ni cifrado en la LAN, plantilla de chat ChatML fija.
- **No probado aún en teléfonos reales** (sí compilado y probado en la nube; ver más abajo).

## Emparejar (resumen)

1. **Jefe**: Nexo → "Soy Jefe" → "Importar archivo GGUF…" → elegir el modelo en la lista. Aparece `Servidor activo en http://127.0.0.1:8080/v1`.
2. **Trabajador**: Nexo → "Soy Trabajador" → "Pedir emparejar" en el jefe detectado (o escribir la IP del jefe en "Conexión manual por IP").
3. El **Jefe** confirma el diálogo de solicitud y el **Trabajador** confirma "Aceptar y compartir". El jefe envía el modelo solo y el trabajador muestra la barra de progreso.
4. Emparejamiento iniciado desde el jefe: "Trabajadores detectados" → "Emparejar" → confirmar → el trabajador acepta en su diálogo.

## Usar desde otra app

```bash
curl http://127.0.0.1:8080/v1/models

curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" -H "Authorization: Bearer nexo" \
  -d '{"model":"nexo","messages":[{"role":"user","content":"Hola"}],"max_tokens":128}'

curl -N http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"nexo","stream":true,"messages":[{"role":"user","content":"Cuenta un chiste"}]}'
```

Chatbox/Jan: proveedor "OpenAI compatible", URL `http://127.0.0.1:8080/v1`, clave `nexo`. Para la LAN activa "Permitir acceso desde la LAN" y usa `http://IP-DEL-JEFE:8080/v1`.
Contexto máximo 2048 tokens. Una petición a la vez por defecto (cola ordenada).

## Modelos GGUF recomendados (Q4_K_M)

| RAM | Modelo | Tamaño |
|---|---|---|
| 1–2 GB | SmolLM2-135M-Instruct o Qwen2.5-0.5B-Instruct | ~100 MB / ~400 MB |
| 2–3 GB | Qwen2.5-0.5B-Instruct, SmolLM2-360M-Instruct, Llama-3.2-1B-Instruct | ~400–800 MB |
| 3–4 GB | Qwen2.5-1.5B-Instruct | ~1,0 GB |
| 6 GB+ | Qwen2.5-3B-Instruct | ~2,0 GB |

Nexo exige `tamaño × 1,10 + 160 MB` de RAM libre para incluir un teléfono en el reparto. Prefiere modelos Instruct con plantilla ChatML (Qwen2.5, SmolLM2). Un modelo de 1 GB no cabe en un teléfono de 1 GB.

## Límites reales de Android

- Algunos fabricantes (Xiaomi, Huawei, Samsung, Oppo…) matan servicios en segundo plano: activa "Inicio automático" y "Sin restricciones de batería".
- El servicio en primer plano, el WakeLock parcial y el WifiLock ayudan con la pantalla apagada, pero Android puede detener la app si falta memoria. Los trabajadores reconectan solos al volver.
- El WiFi debe permitir tráfico entre dispositivos (si no, conexión manual por IP).

## Compilar y probar

Ver `README.md` completo en el código fuente (`gradle :app:assembleRelease`, `gradle :app:testReleaseUnitTest`; nativos con `tools/build_native.sh` y llama.cpp tag `b4699`).

Probado en la nube: compilación del `.so` (arm64-v8a, armeabi-v7a y host Linux), APK firmado, y pruebas JUnit (reparto, protocolo, transferencia reanudable con SHA-256, servidor OpenAI con streaming/cola/errores, despacho con reintentos, UTF-8) más inferencia real con llama.cpp en el host (SmolLM2-135M Q4_K_M). Falta probar en teléfonos reales: el `.so` de Android, descubrimiento/transferencia por WiFi real, reconexión, segundo plano por fabricante y apps externas.
