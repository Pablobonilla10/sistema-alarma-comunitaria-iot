# Sistema Comunitario de Alarmas y Sirenas IoT (MQTT + SignalR + FCM)

![Estado](https://img.shields.io/badge/Estado-Desplegado%20en%20Producci%C3%B3n-0D9488?style=flat-square)
![Periodo](https://img.shields.io/badge/Periodo-Nov%202026-1E3A5F?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-.NET%2010%20%7C%20SignalR%20%7C%20MQTTnet%20%7C%20SQL%20Server-512BD4?style=flat-square)
![Mobile](https://img.shields.io/badge/Android-.NET%2010%20Nativo%20%7C%20FCM%20%7C%20Docker-0284C7?style=flat-square)

> **Nota sobre propiedad intelectual y seguridad:** Este repositorio documenta la arquitectura técnica (*Case Study*) y la evidencia operativa de una plataforma IoT de seguridad comunitaria. Por confidencialidad y protección de propiedad intelectual, el código fuente (backend, app móvil y firmware), las configuraciones de servidor, los certificados y las credenciales de dispositivos se mantienen en repositorios e infraestructura privada.

---

## 1. Resumen Ejecutivo

Plataforma integral de gestión de **alarmas y sirenas comunitarias por sector** que conecta dispositivos físicos en campo con una aplicación móvil Android nativa y un backend contenerizado en la nube. Permite autenticar vecinos y administradores, administrar sectores y dispositivos, supervisar conectividad y nivel de señal en tiempo real, activar o apagar sirenas individuales con confirmación bidireccional, intercambiar mensajería vecinal y distribuir alertas push críticas con sirena sonora continua.

* **Periodo:** Noviembre de 2026.
* **Problema resuelto:** Centralizar la activación remota, trazable y autorizada de sirenas comunitarias reduciendo falsas alarmas, sincronizando el estado reflejado en la aplicación con la confirmación real del hardware en campo y alertando instantáneamente a todo el sector aun con el teléfono bloqueado.
* **Alcance técnico:** Solución completa en **.NET 10** (ASP.NET Core Web API + app Android nativa sin MAUI), comunicación en tiempo real con **SignalR**, control IoT con **MQTT** y *Last Will and Testament* (LWT), persistencia en **SQL Server** con migraciones EF Core, alertas críticas con **Firebase Cloud Messaging (FCM)** y despliegue en contenedores **Docker**.

---

## 2. Arquitectura del Sistema

```mermaid
flowchart LR
    subgraph APP["App Móvil Android (.NET 10 Nativo)"]
        UI["Activities / Fragments XML<br/>(Alarmas, Admin, Chat)"]
        SVC_APP["Servicios Locales<br/>(REST, SignalR, Sesión)"]
        FCM_SVC["Foreground Service FCM<br/>(Sirena en bucle + Vibración)"]
        UI <--> SVC_APP
    end

    subgraph CLOUD["Infraestructura VPS Linux (Docker + Proxy HTTPS)"]
        PROXY["Proxy Inverso HTTPS<br/>(Caddy)"]
        subgraph API["Backend ASP.NET Core 10 (.NET 10)"]
            REST["Controllers REST<br/>(JWT + Roles / Sectores)"]
            HUB["SignalR Hub<br/>(Eventos y Chat por Sector)"]
            CORE["Servicios Core<br/>(MQTTnet, Firebase Admin, JWT)"]
            REST <--> CORE
            HUB <--> CORE
        end
        DB[("SQL Server 2022<br/>(Entity Framework Core 10)")]
        BROKER["Broker MQTT<br/>(Eclipse Mosquitto)"]
        PROXY <--> REST
        PROXY <--> HUB
        CORE <--> DB
        CORE <--> BROKER
    end

    subgraph EXT["Nube de Notificaciones"]
        FCM["Firebase Cloud Messaging<br/>(Multicast por Sector)"]
    end

    subgraph FIELD["Hardware en Campo"]
        MCU["Nodo IoT Wi-Fi (ESP32)<br/>Aprovisionamiento Portal Cautivo"]
        SIREN["Etapa de Potencia / Relé<br/>y Sirena Física"]
        MCU --> SIREN
    end

    SVC_APP <-->|"HTTPS / REST + JWT"| PROXY
    SVC_APP <-->|"WebSocket / SignalR + JWT"| PROXY
    CORE -->|"Admin SDK (Prioridad Alta)"| FCM
    FCM -->|"Push Data / Alerta"| FCM_SVC
    BROKER <-->|"MQTT (Comandos / ACK / LWT)"| MCU
```

### Estructura Modular de la Solución
La solución agrupa dos proyectos desacoplados:
* **Backend `.NET 10` Web API:** Organizado en `Controllers` (API REST y autorización), `Data` (contexto EF Core y carga inicial), `DTOs` (contratos), `Hubs` (SignalR), `Models` (usuarios, sectores, alarmas, eventos, chat y tokens), `Services` (JWT, MQTT, Firebase y auxiliares), `Migrations` (evolución de esquema SQL Server) y `Secrets` (ubicación externa reservada para credenciales administrativas).
* **Aplicación Móvil `.NET 10` para Android (nativa, sin .NET MAUI):** UI basada en `Activity`, `Fragment`, diseños XML y componentes AndroidX, organizada en `Activities`, `Fragments`, `Adapters`, `Services` (API, sesión, SignalR, FCM y audio), `Models`, `Config` y `Resources` (XML, iconos, temas, cadenas y audio).

---

## 3. Stack Tecnológico

### Backend e Infraestructura
| Capa | Tecnologías y Paquetes Principales |
| :--- | :--- |
| **Framework y Runtime** | `.NET 10` · `ASP.NET Core Web API` · `OpenAPI` (`Microsoft.AspNetCore.OpenApi`) |
| **Datos y Migraciones** | `Entity Framework Core 10` (`Microsoft.EntityFrameworkCore.SqlServer 10.0.0`, `Tools 10.0.0`) · **SQL Server 2022** |
| **Tiempo Real e IoT** | `SignalR` · `MQTTnet 4.3.7.1207` · Broker **Eclipse Mosquitto** |
| **Notificaciones Push** | `FirebaseAdmin 3.7.1` (FCM multicast por sector) |
| **Seguridad y Cifrado** | `Microsoft.AspNetCore.Authentication.JwtBearer 10.0.0` · `BCrypt.Net-Next 4.0.3` |
| **Contenedores y Despliegue** | `Dockerfile` multi-etapa (SDK → runtime ASP.NET Core 10) · `Docker Compose` · Proxy inverso **Caddy** sobre VPS Linux · Variables de entorno externas y despliegue automatizado YAML |

### Aplicación Móvil Android (`.NET 10` Nativo)
| Aspecto | Detalle Técnico |
| :--- | :--- |
| **Plataforma y UI** | `.NET 10` para Android (API mínimo `24`) · `AndroidX AppCompat`, `ConstraintLayout`, `RecyclerView`, `SwipeRefreshLayout` · `Material Components` · Recursos XML nativos |
| **Tiempo Real y Push** | `Microsoft.AspNetCore.SignalR.Client 11.0.0` · `Xamarin.Firebase.Messaging 126.0.1` |
| **Persistencia Local y Alertas** | `SharedPreferences` (sesión, token, expiración y sector) · Servicio en primer plano con canales de notificación diferenciados (emergencia y vecinal), vibración continua y sirena en bucle |

---

## 4. Flujos Operativos Principales

### A. Autenticación, Roles y Sesión Persistente
1. El usuario inicia sesión y el backend valida su estado activo y el hash **BCrypt**.
2. Se emite un **JWT HMAC** con emisor, audiencia, expiración, rol, identidad, sectores autorizados y bandera de cambio obligatorio de contraseña.
3. La aplicación persiste la sesión y el sector seleccionado de forma local, adjuntando el token tanto en llamadas REST como en la conexión **SignalR**.
4. Si la cuenta requiere renovación de contraseña, las políticas del backend bloquean el acceso a funciones operativas hasta completar el cambio. Al cerrar sesión se limpia el estado local y se desvincula el token FCM.

### B. Supervisión de Estado y Conectividad en Vivo
1. La app solicita el catálogo de alarmas del sector autorizado (el backend filtra por pertenencia al sector o privilegios administrativos), incluyendo estado lógico, actividad, conectividad, última conexión y potencia de señal.
2. Los dispositivos en campo publican reportes de estado y registro **LWT (*Last Will and Testament*)** vía MQTT.
3. El backend actualiza **SQL Server** y propaga los cambios al grupo **SignalR** del sector, actualizando la interfaz en vivo. Los administradores cuentan además con consulta directa del estado de conectividad del servicio MQTT.

### C. Activación y Apagado Individual con Confirmación Correlacionada
1. **Encendido:** Al confirmar la activación desde la app, el backend verifica usuario activo, rol, sector, disponibilidad y ausencia de operaciones en curso; bloquea concurrencia mediante **semáforos por alarma**, asocia al usuario activador, registra un evento correlacionado y publica el comando MQTT hacia el dispositivo.
2. **Confirmación de hardware:** El backend espera la confirmación confiable (*ACK*) del nodo físico dentro de un tiempo máximo configurable. Si coincide con el estado solicitado, persiste el cambio en SQL Server, emite el evento por SignalR y envía la alerta FCM multicast al sector; ante *timeout* o rechazo, restaura el estado previo.
3. **Apagado controlado:** Únicamente el **usuario activador** o un **administrador** puede apagar una sirena encendida. Tras el comando MQTT y su confirmación correlacionada, se libera la asociación del activador, se actualiza SQL Server/SignalR y se notifica el apagado al sector.

### D. Alertas Push Críticas (FCM) y Chat Vecinal
* **Activación de emergencia:** El backend envía mensajes multicast de **prioridad alta** (solo carga de datos, sin bloque estándar de notificación) a los usuarios activos del sector. Android inicia un **servicio en primer plano** bajo el canal de emergencia, reproduciendo una sirena en bucle y vibración continua que pueden detenerse desde la notificación o al desbloquear el equipo.
* **Chat y apagados:** Utilizan el canal vecinal con prioridad normal y presentación estándar de Android, sincronizados en vivo mediante SignalR por sector.

---

## 5. Seguridad, Confiabilidad y Operación

* **Control de acceso granular:** JWT HMAC con validación estricta de emisor, audiencia y tiempo de vida; roles diferenciados (administrador/usuario), aislamiento por pertenencia a sectores, contraseñas protegidas con BCrypt y restricción de apagado exclusiva al activador o administrador.
* **Integridad de comandos IoT:** Identificadores únicos para dispositivos, sectores, usuarios y tokens FCM; semáforos por alarma para evitar condiciones de carrera; eventos correlacionados solicitud↔confirmación; confirmaciones MQTT confiables con *timeout* configurable y reversión automática ante fallos.
* **Resiliencia de red y ciclo de vida:** Reconexión periódica MQTT con suscripciones persistentes, detección de caídas físicas mediante **LWT**, desconexión controlada al apagar el backend, reconexión automática de SignalR con reintentos iniciales y depuración automática de tokens FCM obsoletos.
* **Operación en producción:** Configuración externalizada mediante variables de entorno para base de datos, JWT, MQTT y Firebase; imagen Docker multi-etapa preparada para producción y registros (*logs*) estructurados de conectividad, errores MQTT, fallos FCM y arranque del servicio.

---

## 6. Evidencia Visual

### Operación en Tiempo Real (Vista Usuario)
| Panel de alarmas y activación | Chat vecinal por sector |
| :---: | :---: |
| <img src="./media/imagen5.jpg" width="260" alt="Panel de alarmas con estado en línea, señal Wi-Fi e historial de eventos" /> | <img src="./media/imagen1.jpg" width="260" alt="Chat vecinal en tiempo real por sector" /> |

### Panel de Administración (`.NET 10` Nativo)
| Sectores | Usuarios | Alarmas y broker MQTT |
| :---: | :---: | :---: |
| <img src="./media/imagen4.jpg" width="250" alt="Administración de sectores con conteo de usuarios y alarmas" /> | <img src="./media/imagen3.jpg" width="250" alt="Administración de usuarios por sector" /> | <img src="./media/imagen2.jpg" width="250" alt="Administración de alarmas y estado del broker MQTT" /> |