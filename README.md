
<div align="center">

#  SmartRoad S.O.S.

### Sistema inteligente de detección de somnolencia y prevención de riesgos viales

**Tecnología al servicio de la seguridad vial.**

</div>

---

##  Descripción del proyecto

SmartRoad S.O.S. es una solución tecnológica orientada a la detección de señales de somnolencia, fatiga y distracción en conductores mediante inteligencia artificial y visión computacional.

El sistema integra una aplicación móvil, una plataforma web administrativa y una API REST, permitiendo monitorear el estado del conductor, generar alertas preventivas y gestionar eventos de riesgo.

La solución está dirigida principalmente a conductores de vehículos que no cuentan con sistemas avanzados de asistencia a la conducción (ADAS) incorporados de fábrica.

El proyecto fue desarrollado como parte del programa Tecnólogo en Análisis y Desarrollo de Software (ADSO) del Servicio Nacional de Aprendizaje (SENA).

---

## Objetivo general

Desarrollar un prototipo tecnológico que permita detectar señales de somnolencia y fatiga en conductores de vehículos particulares y generar alertas preventivas para contribuir a la prevención de accidentes de tránsito.

## Objetivos específicos

- Implementar mecanismos de detección de señales de somnolencia mediante inteligencia artificial y visión computacional.
- Desarrollar un sistema de alertas preventivas que advierta al conductor ante posibles situaciones de riesgo.
- Integrar una aplicación móvil, una plataforma web y una API REST para la gestión de información.
- Evaluar el funcionamiento del prototipo mediante pruebas funcionales.

---

##  Características principales

-  Detección facial mediante visión computacional.
-  Análisis de señales de somnolencia mediante MediaPipe y PERCLOS.
-  Generación de alertas sonoras, visuales y de vibración, según el componente.
-  Botón de emergencia SOS.
-  Integración de información de ubicación.
-  Clasificación del riesgo mediante indicadores visuales.
-  Panel administrativo de monitoreo.
-  Gestión de conductores, vehículos y eventos.
-  Aplicación móvil multiplataforma.
-  Autenticación mediante JWT.
-  Almacenamiento de información en MySQL.
-  Comunicación de eventos en tiempo real mediante SSE.
-  Documentación de la API mediante Swagger.
-  Despliegue de servicios en Railway.

---

##  Arquitectura del sistema

SmartRoad S.O.S. utiliza una arquitectura modular y desacoplada que facilita la comunicación entre sus componentes, el mantenimiento y la incorporación de nuevas funcionalidades.



### Componentes principales

| Componente | Tecnología | Función |
|---|---|---|
| Aplicación móvil | Flutter y Dart | Interfaz del conductor, monitoreo, SOS e historial. |
| Frontend web | React, Vite y Tailwind CSS | Administración, monitoreo y visualización de eventos. |
| Backend | Node.js y Express | Procesamiento de solicitudes y lógica de negocio. |
| Base de datos | MySQL | Persistencia de información. |
| Visión computacional | MediaPipe y PERCLOS | Análisis de señales faciales asociadas a la somnolencia. |
| Autenticación | JWT | Control de acceso a servicios protegidos. |
| Comunicación | REST y SSE | Intercambio de información y eventos en tiempo real. |
| Documentación | Swagger | Consulta y prueba de endpoints. |
| Infraestructura | Railway | Despliegue de servicios en la nube. |
| Control de versiones | Git y GitHub | Gestión del código fuente. |

> La versión actual se encuentra orientada al software. La incorporación de hardware especializado mediante ESP32 corresponde a una alternativa de evolución futura.

---

##  Estructura del repositorio

El proyecto está organizado mediante una estructura monorepo.

```text
SmartRoad/
├── backend/          # API REST y lógica de negocio
├── web/              # Plataforma web administrativa
├── mobile/           # Aplicación móvil Flutter
├── docs/             # Documentación técnica
├── CHANGELOG.md      # Historial de cambios
└── README.md         # Documentación principal
```

---

##  Requisitos previos

Antes de ejecutar el proyecto, es necesario contar con las siguientes herramientas:

| Herramienta | Propósito |
|---|---|
| Git | Clonación del repositorio. |
| Node.js | Ejecución del backend y frontend. |
| pnpm | Gestión de dependencias JavaScript. |
| MySQL | Motor de base de datos. |
| Flutter SDK | Ejecución de la aplicación móvil. |
| Android Studio | Emulación o compilación de la aplicación Android. |

---

##  Instalación y ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/bandreswscanga-debug/SmartRoad.git

cd SmartRoad
```

### 2. Configurar el backend

Ingresar al directorio correspondiente:

```bash
cd backend

pnpm install
```

Crear o configurar el archivo `.env` dentro de la carpeta `backend`.

Ejemplo de configuración:

```env
MYSQL_URL=mysql://USUARIO:CONTRASENA@localhost:3306/smartroad_sos
CORS_ORIGIN=http://localhost:5173,http://localhost:4173
```

Configurar también las variables de autenticación JWT y demás servicios requeridos, de acuerdo con la configuración del backend.

> Los valores anteriores son ilustrativos. No utilizar credenciales reales dentro del repositorio.

Inicializar la base de datos:

```bash
pnpm db:setup
```

Iniciar el servidor:

```bash
pnpm start
```

Servicios disponibles:

| Servicio | URL local |
|---|---|
| Backend | http://localhost:4000 |
| Estado del servidor | http://localhost:4000/api/health |
| Swagger UI | http://localhost:4000/api/docs |

### 3. Ejecutar el frontend web

Desde la raíz del proyecto:

```bash
cd web

pnpm install

pnpm dev
```

Acceder desde el navegador:

```text
http://localhost:5173
```

Para generar una compilación de producción:

```bash
pnpm build
```

Los archivos compilados se generan en `web/dist`.

### 4. Ejecutar la aplicación móvil

Desde la raíz del proyecto:

```bash
cd mobile

flutter pub get

flutter run
```

Para generar un APK de instalación:

```bash
flutter build apk --release
```

La aplicación dispone de pantallas de:

- Inicio de sesión.
- Monitoreo.
- Emergencia SOS.
- Historial de eventos.
- Configuración.

Para conectar la aplicación con el backend local desde un emulador Android, se utiliza:

```text
http://10.0.2.2:4000
```

La URL de conexión puede configurarse en:

```text
mobile/lib/services/api.dart
```

Para dispositivos físicos o ambientes de producción, se debe utilizar una dirección accesible desde el dispositivo.

---

## Documentación de la API REST

El backend proporciona endpoints para la autenticación, gestión de información, monitoreo y procesamiento de eventos.

| Método | Endpoint | Descripción |
|---|---|---|
| POST | `/api/auth/login` | Autenticación de usuarios. |
| GET | `/api/health` | Verificación del estado del servidor. |
| GET | `/api/dashboard/summary` | Resumen del panel administrativo. |
| GET | `/api/vehicles` | Consulta de vehículos. |
| GET | `/api/events` | Consulta del historial de eventos. |
| GET | `/api/alerts` | Consulta de alertas. |
| GET | `/api/config` | Consulta de configuración. |
| PUT | `/api/config` | Actualización de configuración. |
| POST | `/api/telemetry/event` | Registro de eventos de telemetría. |
| POST | `/api/telemetry/drowsiness-test` | Registro de pruebas de somnolencia. |
| GET | `/api/live/stream` | Transmisión de eventos mediante SSE. |
| GET | `/api/safe-zones` | Consulta de zonas seguras. |
| GET | `/api/system/logs` | Consulta administrativa de registros del sistema. |
| GET | `/api/docs` | Documentación interactiva mediante Swagger. |

La documentación interactiva se encuentra disponible localmente en:

**[Swagger UI](http://localhost:4000/api/docs)**

---

##  Inteligencia artificial y detección de somnolencia

El sistema incorpora mecanismos de visión computacional para analizar características faciales relacionadas con el estado de alerta del conductor.

### MediaPipe

Permite identificar puntos de referencia faciales a partir de imágenes capturadas mediante una cámara.

### PERCLOS

Percentage of Eyelid Closure es un indicador relacionado con el porcentaje de tiempo durante el cual los ojos permanecen cerrados dentro de un intervalo de observación.

Su utilización permite identificar patrones asociados con posibles estados de somnolencia.

### Clasificación del riesgo

| Indicador | Estado | Descripción |
|---|---|---|
|  Verde | Bajo | Estado sin señales relevantes de riesgo. |
|  Amarillo | Medio | Presencia de señales de advertencia. |
|  Rojo | Crítico | Situación que requiere atención inmediata. |

Los eventos críticos pueden generar alertas preventivas y registros dentro del sistema.

---

##  Gestión de alertas

SmartRoad S.O.S. contempla mecanismos de prevención y seguimiento de situaciones de riesgo.

- Generación de alertas ante eventos críticos.
- Activación manual del sistema SOS.
- Registro del historial de eventos.
- Comunicación en tiempo real con el panel administrativo.
- Prevención de duplicidad de alertas activas.
- Actualización del estado de las alertas.
- Sugerencias de descanso al conductor.

El sistema utiliza Server-Sent Events (SSE) para transmitir novedades desde el backend hacia el panel administrativo.

---

##  Seguridad

El proyecto contempla los siguientes mecanismos de seguridad:

- Autenticación mediante JSON Web Tokens (JWT).
- Control de acceso a endpoints protegidos.
- Configuración de orígenes permitidos mediante CORS.
- Gestión de credenciales mediante variables de entorno.
- Registro de intentos fallidos de autenticación.
- Restricción de acceso a registros administrativos.
- Separación de la lógica de negocio y las interfaces de usuario.

### Protección de credenciales

No publicar información sensible dentro del repositorio:

- Contraseñas de usuarios.
- Credenciales de bases de datos.
- Claves privadas.
- Tokens de autenticación.


---

##  Pruebas y aseguramiento de calidad

Para verificar el funcionamiento de SmartRoad S.O.S. se realizaron pruebas funcionales relacionadas con la autenticación, integración de componentes, persistencia de información y generación de alertas.

| Indicador | Resultado |
|---|---:|
| Casos de prueba funcionales ejecutados | 12 |
| Casos aprobados | 12 |
| Casos fallidos | 0 |
| Tasa de aprobación funcional | 100 % |

Estos resultados corresponden a las pruebas funcionales documentadas por el equipo desarrollador.

No representan una medición de la precisión científica del algoritmo de detección de somnolencia.

### Pruebas automatizadas del backend

```bash
cd backend

pnpm test
```

El backend dispone de una suite automatizada para verificar funcionalidades transversales del sistema.

---

##  Despliegue

SmartRoad S.O.S. utiliza Railway como plataforma de alojamiento en la nube.

El despliegue contempla la configuración de los servicios, las variables de entorno y la conexión con la base de datos.

### Consideraciones de producción

- Configurar las variables de entorno.
- Establecer las credenciales de MySQL.
- Configurar los orígenes permitidos mediante CORS.
- Actualizar la URL del backend utilizada por los clientes.
- Verificar el funcionamiento de los endpoints.
- Supervisar los registros del servidor.
- Monitorear el consumo de recursos y los costos.

La disponibilidad de los servicios depende del estado del despliegue y del plan de alojamiento contratado.

---

##  Valor diferencial e innovación

SmartRoad S.O.S. busca facilitar el acceso a tecnologías de prevención vial mediante la integración de herramientas de software, inteligencia artificial y visión computacional.

Su propuesta de valor se fundamenta en:

- Adaptación a vehículos que no disponen de sistemas avanzados de asistencia a la conducción.
- Aprovechamiento de dispositivos tecnológicos existentes.
- Reducción de la necesidad de adquirir hardware especializado.
- Automatización del monitoreo y las alertas.
- Integración de plataformas web y móviles.
- Arquitectura modular y escalable.
- Utilización de tecnologías de código abierto.

---

## Sostenibilidad

El proyecto busca contribuir al Objetivo de Desarrollo Sostenible 3: Salud y Bienestar, especialmente en materia de seguridad vial.

Su sostenibilidad tecnológica se fundamenta en el mantenimiento del código fuente, la documentación técnica, las copias de seguridad y el aprovechamiento de recursos existentes.

---

## Mantenimiento y evolución

| Actividad | Frecuencia propuesta |
|---|---|
| Corrección de errores | Según necesidad |
| Actualización de dependencias | Mensual |
| Copias de seguridad de MySQL | Semanal |
| Monitoreo de infraestructura | Semanal |
| Revisión de seguridad | Mensual |
| Actualización de documentación | Después de cada cambio |
| Ejecución de pruebas | Después de cada actualización |

### Mejoras futuras

-   Optimizar los algoritmos de detección de somnolencia.
-   Evaluar la precisión bajo diferentes condiciones de iluminación.
-   Medir los tiempos de respuesta de las alertas.
-   Reducir los falsos positivos.
-   Implementar funcionalidades sin conexión a internet.
-   Ampliar los reportes y estadísticas.
-   Incorporar hardware especializado.
-   Fortalecer la automatización de pruebas.
-   Optimizar los costos de infraestructura.

---


##  Equipo desarrollador

Proyecto desarrollado por aprendices del Servicio Nacional de Aprendizaje (SENA).

| Integrante |
|---|
| Angie Carrillo |
| Manuel Felipe Carrillo |
| Daniel Elias Di Marco Borges |
| Oswal Wscanga |

### Información académica

| Elemento | Información |
|---|---|
| Institución | Servicio Nacional de Aprendizaje - SENA |
| Centro de formación | Centro de Biotecnología Agropecuario - CBA |
| Programa | Análisis y Desarrollo de Software - ADSO |
| Ficha | 3293689 |
| Proyecto | SmartRoad S.O.S. |
| Año | 2026 |
| Ubicación | Mosquera, Cundinamarca, Colombia |

---

##  Referencias técnicas

- [Documentación oficial de React](https://react.dev/)
- [Documentación oficial de Flutter](https://docs.flutter.dev/)
- [Documentación oficial de Node.js](https://nodejs.org/docs/latest/api/)
- [Documentación oficial de Express](https://expressjs.com/)
- [Documentación oficial de MySQL](https://dev.mysql.com/doc/)
- [Documentación oficial de MediaPipe](https://ai.google.dev/edge/mediapipe)
- [Documentación oficial de Railway](https://docs.railway.com/)
- [Documentación de Swagger](https://swagger.io/docs/)
- [Documentación de Tailwind CSS](https://tailwindcss.com/docs)
- [Documentación de GitHub](https://docs.github.com/)

---

##  Aviso de responsabilidad

SmartRoad S.O.S. es un prototipo académico de asistencia preventiva. No sustituye el descanso adecuado, la responsabilidad del conductor ni los sistemas de seguridad certificados.

Ante señales de fatiga o somnolencia, el conductor debe detenerse en un lugar seguro y descansar antes de continuar su recorrido.

---

<div align="center">

###  SmartRoad S.O.S.

**Innovación, inteligencia artificial y seguridad vial.**

Desarrollado por aprendices SENA — ADSO © 2026


</div>
