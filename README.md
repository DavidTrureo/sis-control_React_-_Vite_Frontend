# SIS-Control Dashboard — Panel Web de Administración y Supervisión

Panel web de control operativo, analítica en tiempo real y administración de **SIS-Control**, construido con **React 19**, **TypeScript 6** y **Vite 8**.

Desplegado en producción sobre **Firebase Hosting** ([https://vito-sis-control.web.app](https://vito-sis-control.web.app)), conectado vía HTTPS y autenticación JWT al backend de **SIS-Control** en Google Cloud Run.

---

## Características Principales

* **Dashboard Ejecutivo y Analítica (`Home.tsx`):**
  * KPIs en tiempo real de guardias desplegados, instalaciones activas, rondas en curso/completadas y alertas pendientes.
  * Gráficos interactivos con **Recharts** (incidentes por gravedad, tendencias de rondas y rendimiento operativo).
  * Generador de **SITREP Ejecutivo con IA** (Google Gemini), análisis predictivo de riesgos y exportación de reportes imprimibles.
  * Modal de detalle de rondas con checklist punto por punto y galería de evidencias fotográficas.
* **SIS Copilot IA Flotante (`CopilotSIS.tsx`):** Consola conversacional flotante conectada a `POST /api/ai/copilot` para consultar en lenguaje natural sobre personal activo, rondas e incidentes.
* **Avisos Administrativos con Prioridad (`DashboardLayout.tsx`):** Emisión masiva a todos los guardias en terreno con selector de prioridad:
  * **Informativo (Normal)** (`📢 [AVISO ADMINISTRATIVO]`)
  * **Urgente / Operativo** (`🚨 [COMUNICADO URGENTE]`)
* **Monitoreo GPS en Tiempo Real (`RealTimeMonitor.tsx`):**
  * Mapa interactivo con **Leaflet / React-Leaflet**.
  * Cálculo de distancia perimetral en metros (fórmula Haversine) entre cada guardia y su instalación asignada.
  * Telemetría de estado online/desconexión GPS con marca temporal estricta en formato 24 h.
  * Envío remoto de solicitudes de **Verificación de Presencia (Prueba de Vida)** y control de jornadas activas.
* **Alertas e Incidentes (`AlertsAndIncidents.tsx`):** Gestión completa de alertas de pánico (SOS) y reportes de terreno con filtros por severidad/estado, inspección de fotografías de evidencia, ubicación GPS y flujo de resolución con trazabilidad de responsable.
* **Consola del Supervisor (`SupervisorConsole.tsx`):** Panel táctico para supervisión de personal asignado, monitoreo de rondas activas y gestión operativa inmediata.
* **Gestión de Instalaciones y Checkpoints (`InstallationsManagement.tsx`):**
  * Alta, edición y activación/desactivación de instalaciones con radio perimetral configurable y geocodificación automática de direcciones.
  * Administración de puntos de control NFC/QR, orden secuencial de patrullaje y **generación/impresión de códigos QR**.
* **Gestión de Personal (`UserManagement.tsx`):** CRUD de administradores, supervisores y guardias (RUT, correo, teléfono, rol y estado) con exportación CSV.
* **Bitácora de Auditoría (`AuditLog.tsx`):** Visualización filtrable por usuario, entidad y acción (incluyendo `SEND_ANNOUNCEMENT`, inicios de sesión y cambios administrativos) con descarga directa a **CSV / Excel**.
* **Cumplimiento Legal (`LegalPage.tsx`):** Páginas públicas dedicadas para **Política de Privacidad** y **Condiciones del Servicio**, alineadas con la **Ley N° 21.719** de Protección de Datos Personales y la normativa de geolocalización laboral de la Dirección del Trabajo (Chile).
* **Gestión de Cuenta y Seguridad:** Modal de perfil (foto, datos personales y cambio de contraseña), interceptores Axios para JWT y manejo automático de sesiones expiradas (`401`), más `ErrorBoundary` global.

---

## Stack Tecnológico

* **Core:** React **19.2** · TypeScript **6.0** · Vite **8.1**
* **Visualización y Mapas:** Recharts **3.9** · Leaflet **1.9** · React-Leaflet **5.0**
* **UI e Iconografía:** Lucide React **1.23** · Diseño Dark Mode con estética glassmorphism táctica
* **Comunicación HTTP:** Axios **1.18** con interceptores JWT (`src/services/api.ts`)
* **Infraestructura / Hosting:** Firebase Hosting (con cabeceras HTTP de seguridad `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` y `Permissions-Policy`) + reglas de Firebase Storage (`storage.rules`).

---

## Requisitos Previos

* [Node.js](https://nodejs.org/) v18 o superior (v20/22 recomendada)
* `npm` v9 o superior
* Acceso al backend de **SIS-Control** (local en `http://localhost:8080` o instancia en Cloud Run)

---

## Instalación, Configuración y Despliegue

### 1. Clonar e instalar dependencias
```bash
git clone https://github.com/DavidTrureo/sis-control_React_-_Vite_Frontend.git
cd sis-control_React_-_Vite_Frontend
npm install
```

### 2. Configurar la URL del Backend
La aplicación lee la variable de entorno `VITE_API_URL` definida en `src/services/api.ts` (por defecto `http://localhost:8080` en desarrollo):

* Para desarrollo local, puedes crear `.env.local`:
  ```env
  VITE_API_URL=http://localhost:8080
  ```
* Para producción, `.env.production` apunta al servicio de Cloud Run:
  ```env
  VITE_API_URL=https://sis-control-backend-64069146165.southamerica-west1.run.app
  ```

### 3. Ejecutar en desarrollo
```bash
npm run dev
```
Disponible en `http://localhost:5173`.

### 4. Compilar para producción y desplegar en Firebase Hosting
```bash
npm run build
npx firebase deploy --only hosting
```

---

## Estructura del Proyecto

```text
SIS-Control-Dashboard/
├── firebase.json                 # Configuración de Firebase Hosting, rewrites SPA y cabeceras de seguridad
├── .firebaserc                   # Proyecto Firebase (vito-sis-control)
├── storage.rules                 # Reglas de seguridad para evidencias en Firebase Storage
├── .env.production               # Endpoint de producción (VITE_API_URL)
├── package.json
└── src/
    ├── App.tsx                   # Enrutador principal, sesión y rutas públicas legales
    ├── main.tsx                  # Punto de entrada React + ErrorBoundary + ToastProvider
    ├── index.css / App.css       # Tema oscuro corporativo y estilos glassmorphism
    ├── assets/                   # Logos oficiales y recursos estáticos
    ├── context/
    │   └── ToastContext.tsx      # Sistema global de notificaciones toast
    ├── services/
    │   └── api.ts                # Cliente Axios, TokenService e interceptores JWT
    ├── utils/
    │   └── dateUtils.ts          # Formateo estricto 24h y fechas locales (Chile)
    ├── components/
    │   ├── DashboardLayout.tsx   # Sidebar, header, perfil de cuenta y modal Aviso Admin con prioridad
    │   ├── CopilotSIS.tsx        # Chat flotante interactivo con IA (SIS Copilot)
    │   └── ErrorBoundary.tsx     # Captura segura de errores de renderizado
    └── pages/
        ├── Login.tsx                    # Autenticación de administradores y supervisores
        ├── Home.tsx                     # Dashboard KPIs, gráficos Recharts, SITREP IA y detalle de rondas
        ├── RealTimeMonitor.tsx          # Mapa Leaflet en vivo, Haversine y Prueba de Vida
        ├── AlertsAndIncidents.tsx       # Gestión de SOS, evidencias y resolución de incidentes
        ├── SupervisorConsole.tsx        # Consola táctica de supervisión
        ├── InstallationsManagement.tsx  # Instalaciones, geocoding, checkpoints NFC y códigos QR
        ├── UserManagement.tsx           # Gestión de personal y exportación CSV
        ├── AuditLog.tsx                 # Bitácora de auditoría y exportación CSV/Excel
        └── LegalPage.tsx                # Política de Privacidad y Condiciones del Servicio
```
