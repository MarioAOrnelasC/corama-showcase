# CODEBASE.md — CORAMA
## Mapa de Arquitectura del Código

Este documento describe la estructura del proyecto, el propósito de cada archivo clave, su importancia relativa y qué partes son más relevantes para entender el sistema. Se omiten archivos estáticos generados (PDF.js, imágenes SVG, assets de terceros).

---

## Visión General de la Arquitectura

```
corama3/
├── app.py                      ← Núcleo del backend (Flask, ~9,200 líneas)
├── ai_assistant_enhanced.py    ← Módulo de Asistente IA
├── cs_processor.py             ← Procesador de Capability Statements
├── proposal_worker.py          ← Worker de propuestas desacoplado (anti-OOM)
├── templates/                  ← Vistas Jinja2 (HTML)
├── static/                     ← CSS, JS, imágenes, PDF.js
├── frontend/                   ← App React/TypeScript (dashboard post-login)
└── tests/                      ← Suite de pruebas
```

---

## Archivos de Backend (Python)

### `app.py` — ⭐⭐⭐⭐⭐ Crítico
**Tamaño:** ~18,827 líneas | **441 funciones Flask**  
El corazón de toda la aplicación. Contiene absolutamente todo: rutas Flask, conexión a Firebase, integración con Qdrant, lógica del dashboard, sistema de créditos, endpoints del Asistente IA, integración con Stripe, y gestión de sesiones.

**Secciones clave dentro del archivo:**
| Líneas (aprox) | Contenido |
|---|---|
| 1–350 | Imports, configuración de Flask, inicialización de Firebase y Qdrant |
| 350–1,000 | Rutas de autenticación (Login, Signup, Logout, Google OAuth) |
| 1,000–2,500 | Landing page, páginas públicas, FAQ, About Us |
| 2,500–4,000 | Dashboard (`/welcome`), contratos, búsqueda Qdrant |
| 4,000–5,500 | Asistente IA, generación de propuestas, subida de Capability Statements |
| 5,500–7,000 | Directorio CORAMA (perfiles de empresa, búsqueda, edición) |
| 7,000–8,000 | Sistema de créditos, Stripe Checkout, webhooks |
| 8,000–9,200 | Funciones utilitarias, health check, manejo de errores |

> ⚠️ **Deuda técnica conocida:** Este archivo debería eventualmente dividirse en blueprints Flask por dominio (auth, dashboard, directory, credits). La migración es compleja por las dependencias globales (Firebase, Qdrant, sesión).

---

### `ai_assistant_enhanced.py` — ⭐⭐⭐⭐⭐ Crítico
Módulo del Asistente IA avanzado. Maneja:
- Múltiples tipos de acción (`bid_response`, `capability_statement`, `full_proposal`, `contract_analysis`).
- Inyección de contexto desde el Capability Statement del usuario (PDF → texto → contexto GPT-4).
- Prompt engineering específico para contratos gubernamentales (lenguaje FAR/DFARS).
- Gestión del sistema de créditos: cada acción de IA consume créditos antes de ejecutarse.
- Sistema de conteo de tokens para prevenir exceder límites de contexto de GPT-4.

**Función central:** `EnhancedAIAssistant.process_request()` — router principal que despacha cada tipo de acción al handler correspondiente.

---

### `cs_processor.py` — ⭐⭐⭐⭐ Muy importante
Procesador de Capability Statements. Recibe el PDF subido por el usuario y:
1. Extrae texto con PyMuPDF.
2. Lo divide en chunks semánticos.
3. Genera embeddings OpenAI para cada chunk.
4. Los almacena en Qdrant (colección por usuario).
5. Genera un archivo `matches.csv` con los top 5 contratos más relevantes para el perfil de la empresa.

Este archivo es el puente principal entre el perfil del usuario y el sistema de matching de contratos.

---

### `proposal_worker.py` — ⭐⭐⭐⭐ Muy importante
Proceso worker independiente para generación de propuestas completas (Full Proposal). Corre como un proceso separado del servidor Flask para evitar bloquear los workers de Gunicorn (solución al crash OOM — ver ADR-009 en DECISIONS.md).

**Flujo:** Recibe `job_id` → lee parámetros desde Firebase → llama a GPT-4 múltiples veces → genera propuesta completa → guarda resultado → actualiza estado del job en Firebase.

Tiene su propio archivo de dependencias: **`worker_requirements.txt`** (versión ligera de requirements con solo las dependencias necesarias para el worker).

---

### `test_functions.py` — ⭐⭐⭐ Importante
Suite de pruebas funcionales que verifica los endpoints principales. Corre con `python3 test_functions.py` (no usa pytest).

Prueba: autenticación con credenciales de test, carga del dashboard, búsqueda de contratos, endpoints de la API del Directorio.

---

### `test_qdrant_connection.py` — ⭐⭐ Útil
Script de diagnóstico para verificar conectividad con Qdrant Cloud y el estado de la colección `government_contracts`. Útil para debugging después de cambios de configuración.

---

## Templates Jinja2 (HTML Server-Side)

Las páginas pre-login siguen siendo renderizadas por Flask + Jinja2. Las páginas post-login usan el frontend React.

### `templates/welcome.html` — ⭐⭐⭐⭐⭐ Crítico
El dashboard principal de contratos. Contiene:
- Tabla de 7 columnas de contratos de Qdrant (con paginación y búsqueda vectorial).
- JavaScript para `performDashboardSearch()` y `populateContractTable()`.
- Sistema de carga asíncrona de estadísticas.

### `templates/ai_assistant_room.html` — ⭐⭐⭐⭐⭐ Crítico
Interfaz del Asistente IA (82.8 KB). La plantilla más grande del proyecto.  
Contiene el chat, subida/eliminación de Capability Statements, controles de tipo de acción, y el visor de documentos PDF (PDF.js embebido).

### `templates/capability_builder_enhanced.html` — ⭐⭐⭐⭐⭐ Crítico
El builder paso a paso de Capability Statements (109.5 KB, la plantilla más grande).  
Permite a los usuarios construir su perfil de empresa respondiendo preguntas guiadas, con IA ayudando a mejorar cada sección. El resultado final se convierte en el documento que el sistema usa para matching.

### `templates/landingpage.html` — ⭐⭐⭐⭐ Muy importante
Página de inicio pública. Incluye el background animado (WebGL Dither/Three.js), sección de pricing, testimonios, y CTAs de signup.

### `templates/login.html` — ⭐⭐⭐⭐ Muy importante
Página de login con Firebase Authentication. Incluye reCAPTCHA v3, botón de Google OAuth (redirección), y el formulario email/password.

### `templates/signup.html` — ⭐⭐⭐⭐ Muy importante
Flujo de registro en 2 pasos: 1) Email + verificación OTP, 2) Datos de empresa y contraseña. Bloquea dominios desechables.

### `templates/top_five_results.html` — ⭐⭐⭐⭐ Muy importante
Vista de los 5 contratos más relevantes para el perfil de la empresa. Incluye el botón de exportar PDF (jsPDF + html2canvas).

### `templates/welcome.html` — ⭐⭐⭐⭐ Muy importante
Dashboard post-login de contratos.

### `templates/proposal_start.html` / `proposal_team.html` / `proposal_pricing.html` / `proposal_result.html` — ⭐⭐⭐ Importantes
Flujo multi-página de construcción de propuestas. Cada template corresponde a un paso: Inicio → Equipo → Precios → Propuesta Final.

### `templates/purchase_credits.html` / `templates/credit_history.html` — ⭐⭐⭐ Importantes
Interfaz del sistema de créditos. Muestra balance, historial de uso, y links a paquetes de compra (integra con Stripe Checkout).

---

## Frontend React (TypeScript)

### `frontend/src/App.tsx` — ⭐⭐⭐⭐⭐ Crítico
Componente raíz del SPA React. Define el router (`BrowserRouter` con `basename="/app"`) y todas las rutas de la aplicación. El `basename` es crítico — sin él el routing falla al navegar directamente a URLs internas.

### `frontend/src/context/AuthContext.tsx` — ⭐⭐⭐⭐⭐ Crítico
Context de autenticación global. Gestiona:
- Estado del usuario (logueado/no logueado).
- Integración con Firebase Auth (email/password + Google OAuth redirect).
- `fetchUserProfile()`: carga el perfil y créditos del usuario desde Firebase Realtime DB.
- Prioriza credenciales en `sessionStorage` antes de esperar el resultado de OAuth redirect.

Este archivo fue el origen de varios bugs críticos de autenticación (race conditions).

### `frontend/src/services/api.ts` — ⭐⭐⭐⭐ Muy importante
Capa de API del cliente. Centraliza todas las llamadas `fetch()` al backend Flask. Cada método maneja errores y re-direcciona al login en caso de 401.

### `frontend/src/pages/` — ⭐⭐⭐⭐ Muy importante
Páginas principales del SPA: `Dashboard`, `TopFiveContracts`, `AIAssistant`, `CapabilityBuilder`, `GetMoreCredits`, `CoramaDirectory`.

### `frontend/src/components/` — ⭐⭐⭐ Importante
Componentes reutilizables: `Header` (muestra créditos con animación), `Sidebar` (navegación), `InsufficientCreditsPopup`, `CreditAnimation`.

---

## Archivos de Configuración

### `requirements.txt` — ⭐⭐⭐⭐⭐ Crítico
Dependencias del servidor principal. Las versiones están ancladas exactamente — **no actualizar sin verificar compatibilidad**:
- `qdrant-client==1.11.3` — versión requerida por la API usada.
- `openai==1.35.13` — versión exacta; versiones mayores cambian el API de clients.
- `Flask==3.0.3`, `gunicorn==21.2.0`.

### `worker_requirements.txt` — ⭐⭐⭐ Importante
Dependencias del `proposal_worker.py`. Subconjunto de `requirements.txt` sin las dependencias pesadas del servidor (Flask, Qdrant client). Mantenerlo sincronizado con las dependencias reales del worker.

### `TECHNICAL_HANDOFF.md` — ⭐⭐⭐ Útil
Documento de contexto generado al final de sesiones de Devin AI. Contiene estado actual del proyecto, bugs conocidos y próximos pasos. Útil como punto de partida al retomar el proyecto.

### `.gitignore` — ⭐⭐⭐⭐ Muy importante
Excluye: `.env`, `uploads/`, `bid_uploads_*/`, `static/uploads/`, `__pycache__/`. **Nunca hacer commit de `.env`** — contiene claves de Firebase, Qdrant, OpenAI y Stripe.

---

## Datos Sensibles y Variables de Entorno

El archivo `.env` (excluido del repositorio) debe contener:

```bash
# IA
OPENAI_MARIO=sk-proj-...        # Clave primaria para todos los módulos IA
OPENAI_API_KEY=sk-...           # Fallback

# Qdrant
QDRANT_URL=https://...qdrant.io:6333
QDRANT_API_KEY=...

# Firebase
FIREBASE_SERVICE_ACCOUNT_JSON={"type":"service_account",...}
DATABASE_URL=https://corama-c911e-default-rtdb.firebaseio.com

# Stripe
STRIPE_SECRET_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...

# Email
SMTP_USER=...
SMTP_PASSWORD=...

# reCAPTCHA
RECAPTCHA_SECRET_KEY=...
```
