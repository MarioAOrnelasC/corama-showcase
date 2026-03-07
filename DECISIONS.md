# DECISIONS.md — CORAMA
## Registro de Decisiones Técnicas y Justificaciones Arquitectónicas

Este documento registra las decisiones técnicas más relevantes tomadas durante el ciclo de desarrollo de CORAMA, basado en el historial completo de commits y los documentos de handoff de sesiones de Devin AI. Su objetivo es que cualquier nuevo integrante del equipo entienda el *por qué* detrás de cada cambio.

---

## ADR-001: Migración de FAISS a Qdrant Cloud

### Contexto
CORAMA usa búsqueda semántica para que el Asistente IA recupere documentos relevantes de la base de conocimiento. La implementación original usaba **FAISS** (Meta AI), que almacenaba índices vectoriales localmente en disco.

### Problema
En un entorno PaaS efímero como Render, **el disco se reinicia con cada redeploy**, borrando los índices FAISS. Esto forzaba la regeneración de todos los embeddings al arrancar, causando tiempos de inicio de varios minutos y datos inconsistentes.

### Alternativas Consideradas

| Opción | Decisión |
|---|---|
| Mantener FAISS | Descartada: inviable en entornos PaaS efímeros |
| Pinecone | Descartada: plan gratuito muy limitado en cantidad de vectores |
| Weaviate Cloud | Descartada: sobreingeniería para el tamaño del proyecto |
| **Qdrant Cloud** ✅ | Adoptado: SDK Python limpio, plan gratuito generoso, latencia baja |

### Implementación y Problemas Encontrados

**Problema 1 — Módulos diseñados exclusivamente para FAISS:**
`vector_store.py` (95 líneas) y `vector_analysis.py` (79 líneas) estaban íntimamente acoplados a la API de FAISS. No fue posible simplemente intercambiar la librería.
**Solución:** Se eliminaron ambos módulos y se sustituyeron por llamadas directas al cliente de Qdrant en `app.py`.

**Problema 2 — `faiss-cpu` en requirements.txt causaba fallos de build:**
Esta librería requiere compilar código nativo en C++. Aunque se eliminó el código de Python, la entrada en `requirements.txt` seguía causando errores de compilación oscuros en el build de Render.
**Solución:** Búsqueda exhaustiva con `grep -rn "faiss"` y eliminación de todas las referencias, incluyendo la entrada en `requirements.txt`.

**Problema 3 — Umbral de similitud incorrecto (0.7 en una escala de -1 a 1):**
Después de la migración, la búsqueda del dashboard retornaba 0 resultados aunque internamente encontraba más de 1,160 coincidencias.
**Causa raíz:** El umbral de filtrado estaba configurado en `0.7`, asumiendo que los scores de Qdrant iban de `0 a 1`. Sin embargo, la similitud coseno de Qdrant va de `-1 a 1`, por lo que un umbral de `0.7` era inalcanzable en la práctica.
**Solución:** Se bajó el umbral de `0.7` a `0.0` en `app.py:2427-2429`.

**Commits Relacionados:** `25aa03b`, `bc9c766`, `e8013fb`, `2af8ed7`

---

## ADR-002: Jerarquía y Estandarización de Claves API (OPENAI_MARIO)

### Contexto
La aplicación usa múltiples APIs de OpenAI para distintos módulos (embeddings, chat, análisis). Las variables de entorno para las credenciales tenían nombres inconsistentes y diferentes módulos priorizaban diferentes claves.

### Problema
- Mezcla de convenciones de nomenclatura en `app.py` causaba fallos silenciosos donde se usaba `None` en lugar de la clave real.
- El módulo `ai_assistant_enhanced.py` usaba una clave diferente al del motor de búsqueda, generando comportamientos inconsistentes.
- Al reutilizar la llave de otro colaborador, los costos eran difíciles de atribuir y la clave podía ser revocada en cualquier momento.

### Decisión
1. Se creó una clave personal `OPENAI_MARIO` como clave primaria para todos los módulos de IA del sistema.
2. Se estableció una jerarquía explícita: `OPENAI_MARIO > SMART_SEARCH_OPENAI_API_KEY > OPENAI_API_KEY`.
3. Se estandarizaron todos los nombres de variables de entorno a `SCREAMING_SNAKE_CASE`.

Esta homogeneización afectó 59 líneas de `app.py` (59 adiciones y 59 eliminaciones en el mismo commit, reflejando el intercambio de nombres 1:1).

**Commits Relacionados:** `f3ac102`, `a083120`, `30d7e70`, `1903405`, `c0a3a22`

---

## ADR-003: Dashboard — Migración de Datos desde CSV a Qdrant

### Contexto
El dashboard de contratos gubernamentales cargaba datos desde archivos CSV locales. Esta arquitectura presentaba los mismos problemas de persistencia de FAISS en entornos PaaS: los CSVs se perdían con cada redeploy y no escalaban a miles de contratos.

### Implementación
Se crearon dos nuevas funciones en `app.py`:
- `qdrant_payload_to_dashboard_contract()`: Mapea los campos de Qdrant al formato esperado por el frontend, incluyendo extracción del código NAICS numérico via regex (`\d{2,}`) desde el formato verboso de Qdrant (`"541512 (Computer Systems Design Services)"` → `"541512"`).
- `get_dashboard_contracts_from_qdrant()`: Obtiene hasta 1,500 contratos de la colección `government_contracts` con caché local para reducir llamadas API.

Se actualizó el endpoint `/get_contracts_api` y la función de búsqueda `/dashboard_search` para usar estas nuevas funciones.

**Resultado:** El dashboard muestra 1,160 contratos reales obtenidos de Qdrant, con búsqueda semántica funcional.

**Commits Relacionados:** `38c6f2e`, `e3d3e12`, `b47eb01`

---

## ADR-004: Validación de Búsqueda — Reducción del Mínimo de Caracteres (3→2)

### Contexto
El endpoint de búsqueda `/dashboard_search` rechazaba queries de menos de 3 caracteres con un error 400.

### Problema
Usuarios del sistema buscan frecuentemente por términos cortos: códigos NAICS de 2 dígitos, siglas como "IT", "AI", "HR", etc. El mínimo de 3 caracteres bloqueaba estos casos de uso legítimos.

### Decisión
Se modificó la función `validate_query()` en `app.py:6569-6575` para aceptar queries de 2 o más caracteres.

**Commit Relacionado:** `0906aea`

---

## ADR-005: Columna NAICS en el Dashboard (Layout de 6 a 7 Columnas)

### Contexto
El dashboard mostraba 6 columnas de información por contrato. Se identificó que el código NAICS es fundamental para que las empresas evalúen rápidamente si un contrato es relevante para su sector.

### Implementación
- **Backend** (`app.py:6309-6379`): Extracción del código NAICS numérico via regex desde el payload de Qdrant.
- **Frontend** (`welcome.html:143-151`): Adición del header "NAICS Code" entre "Category" y "Due Date".
- **CSS** (`welcome.css:397-437`): Actualización de `grid-template-columns` de `2fr 1fr 1fr 1fr 1fr 1fr` (6 columnas) a `2fr 1fr 0.8fr 1fr 0.8fr 1.2fr 0.8fr` (7 columnas).

**Problema Encontrado:** Al añadir la 7ª columna con las mismas proporciones, el encabezado "Visit Site" se partía en dos líneas.
**Solución:** Se ajustaron las proporciones fraccionarias de cada columna para compensar el espacio adicional, usando unidades `fr` (flexibles) en lugar de anchos fijos.

**Commit Relacionado:** `0906aea`

---

## ADR-006: Health Check Endpoint para Despliegue en Render

### Contexto
Render puede reiniciar contenedores automáticamente. Sin una señal de que la app está lista, puede enrutar tráfico a contenedores en proceso de inicialización, causando errores 502.

### Decisión
Se añadió el endpoint `GET /health` que retorna `{"status": "ok"}` con HTTP 200. Se configuró en el dashboard de Render como **Health Check Path**, de modo que el tráfico solo se enruta cuando el contenedor está completamente listo.

**Commit Relacionado:** `9f9e5da`

---

## ADR-007: Migración Visual — Fuentes Poppins y Corrección de Enrutamiento React

### Contexto
El frontend de CORAMA está construido en React (TypeScript). Con el cambio de arquitectura hacia servir la app React desde Flask bajo la ruta base `/app/`, surgieron problemas de enrutamiento.

### Problema Principal — Router basename incorrecto
El `BrowserRouter` de React estaba configurado sin un `basename`, por lo que todos los links generados apuntaban a rutas absolutas (ej. `/dashboard`) en lugar de rutas relativas a `/app/dashboard`. Esto causaba que al navegar manualmente a `/app/dashboard` el router no reconociera la ruta.

**Solución:** Se configuró `basename="/app"` en el componente `BrowserRouter` de `App.tsx`.

**Problema Secundario — Fuentes no cargadas:**
Al migrar a producción en Render, las fuentes de la landing page no coincidían con el diseño esperado.
**Solución:** Se unificó el sistema tipográfico migrando todas las referencias a la fuente `Poppins` (Google Fonts) en la `LandingPage` y demás componentes del frontend.

**Commits Relacionados:** `672736a`, `d38cdd4`

---

## ADR-008: PR #10 — Lanzamiento del Módulo CORAMA Directory

### Contexto
El equipo desarrolló en rama separada (`devin/1763486354-merge-directory-to-enhanced`) el módulo más grande del proyecto: el **Directorio CORAMA**, para que los negocios listados en la Cámara sean descubiertos por otros miembros.

### Contenido del PR
- +3,738 líneas de código nuevo en 18 archivos.
- Nuevas vistas HTML: `directory_browse.html`, perfiles de empresa, tarjetas de resultados.
- Rediseño completo del generador de PDFs de propuestas comerciales.
- Mejoras al flujo de autenticación y registro (signup flow).
- Mejoras al Asistente IA: mejor inyección de contexto y prompt engineering más preciso.
- Sistema de créditos mejorado con paquetes de suscripción.

## ADR-009: Resolución de OOM (Out of Memory) — Desacoplamiento de Workers de Gunicorn

### Contexto
En producción en Render, la aplicación Flask corría bajo **Gunicorn** (servidor WSGI) con un número fijo de workers sincrónicos. Cada request HTTP ocupa un worker de Gunicorn durante toda la duración de la operación.

### Problema — Crash por OOM en Producción
La generación de propuestas de contratos con IA (GPT-4) es una operación de larga duración (30-90 segundos) que consume memoria significativa (carga de contexto, múltiples llamadas a la API, construcción del documento final). Al atender múltiples usuarios simultáneos:
1. Cada worker de Gunicorn quedaba **bloqueado** por 30-90 segundos procesando una propuesta.
2. Con todos los workers ocupados, Gunicorn encolaba las demás requests.
3. La memoria RAM del servidor subía exponencialmente hasta provocar un **crash OOM** que Render reiniciaba de forma autónoma.

### Investigación Previa — Intentos Fallidos

**Intento 1 — Paginación y scrolling:**
Se reemplazó la carga completa del dashboard por carga paginada para reducir el payload por request. Alivió el problema parcialmente pero no lo resolvió.
**Commit:** `d84d3b4`

**Intento 2 — SSE (Server-Sent Events) para streaming:**
Se intentó enviar la respuesta del LLM en tiempo real via SSE para liberar el worker más rápido. Sin embargo, Gunicorn en modo síncrono no soporta bien SSE: las conexiones largas seguían bloqueando workers hasta que expiraban.
**Commit:** `91242a9` — *"Replace SSE with polling to prevent Gunicorn worker timeouts"*

**Intento 3 — Limitación de payload Qdrant:**
Se limitó a 50 contratos el caché del dashboard y se restringieron los campos recuperados de Qdrant para reducir memoria por request. Resolvió el OOM del dashboard, pero la generación de propuestas seguía siendo un cuello de botella.
**Commits:** `e0054cd`, `026b976`

### Solución Definitiva — Background Worker Desacoplado

**Decisión:** Diseñar la generación de propuestas como un **job asíncrono** desacoplado del ciclo HTTP de Gunicorn.

1. El request HTTP de un usuario crea un **job** con un ID único y retorna inmediatamente (HTTP 202 Accepted). El worker de Gunicorn queda libre.
2. Un **proceso worker independiente** (separado del servidor web) ejecuta la tarea pesada de GPT-4 en background.
3. El frontend usa **polling** para consultar el estado del job cada pocos segundos hasta que esté listo.

```
Usuario → POST /generate-proposal → [Gunicorn worker] → crear job_id → HTTP 202
                                                                              ↓
Frontend polling: GET /job/{job_id}/status  ←  [Proceso worker] ejecuta GPT-4
```

**Archivos clave:**
- `proposal_worker.py` — Proceso worker con sus propias dependencias (`worker_requirements.txt`).
- `c538930` — *"Add async background worker for contract analysis"*
- `0ef3b6a` — *"Decouple proposal generation from Gunicorn workers to fix production crashes"*
- `03c0aba` — *"Add worker_requirements.txt for proposal_worker.py deployment"*

**Problema Adicional — Análisis PDF en el worker:**
El worker necesitaba acceder a PDFs de contratos para el análisis. En producción, el path local del PDF era diferente al que manejaba la sesión web.
**Solución:** Se añadió soporte para buscar el archivo por coordenadas en Qdrant cuando el path local no existe.
**Commits:** `a87ce48`, `9d0c438`, `e6a7da8`

**Resultado:** Los crashes OOM en producción cesaron. Los workers de Gunicorn ya no se bloquean con operaciones de larga duración.

---

## ADR-010: Arquitectura Escalable del Dashboard — Cálculo Asíncrono de Estadísticas

### Contexto
El dashboard cargaba estadísticas complejas (distribución de categorías, scores de matching, contratos top) de forma síncrona en cada request, generando timeouts bajo carga.

### Decisión
Se adoptó una arquitectura de **enriquecimiento asíncrono**: las estadísticas se calculan en background y se almacenan en caché, el dashboard las sirve directamente desde caché con latencia mínima.

Además, se incorporó un worker de background para el **enriquecimiento automático de NAICS**: contratos sin código NAICS se clasificaban de forma asíncrona usando la API de IA, sin bloquear ningún request HTTP.

**Commits Relacionados:** `d566495` — *"Scalable dashboard architecture with async stats calculation"*, `37e7249` — *"Add concurrent NAICS enrichment via background worker"*

---

## ADR-011: Sistema de Autenticación — Firebase Auth + Google OAuth

### Contexto
CORAMA requiere autenticación de usuarios para acceder al dashboard, al Asistente IA y al sistema de créditos. El sistema original usaba autenticación propia con base de datos SQL.

### Decisión de Stack
Se adoptó **Firebase Authentication** por las siguientes razones:
- Gestión de sesiones, tokens JWT y refresh tokens completamente gestionados por Google.
- Soporte nativo para múltiples proveedores (email/password + Google OAuth) sin implementar OAuth manualmente.
- SDK de Admin para operaciones privilegiadas del backend (lectura/escritura segura de datos de usuario).
- Firebase Realtime Database como almacén de datos de usuario (créditos, perfil, historial).

### Problema 1 — Google OAuth: Popup vs. Redirect

La implementación inicial usaba el método `signInWithPopup()` de Firebase para el botón "Iniciar sesión con Google". En producción, los navegadores modernos bloquean popups por la política **COOP (Cross-Origin-Opener-Policy)**, haciendo que el flujo OAuth fallara completamente de forma silenciosa.

**Solución:** Se migró a `signInWithRedirect()` + `getRedirectResult()`. El usuario es redirigido a la página de Google y regresa a la app después de autenticarse, evitando cualquier popup bloqueado por el navegador.

**Commits:** `64e1950` — *"Switch Google OAuth from popup to redirect flow to fix COOP policy error"*, `e8a5463`, `314f967`, `78243b9`

### Problema 2 — Race Condition en AuthContext (stored credentials vs. OAuth redirect)

Después de migrar a `getRedirectResult()`, surgió una condición de carrera: el `AuthContext` de React intentaba leer el perfil del usuario (`fetchUserProfile`) antes de que Firebase terminara de procesar el resultado de la redirección OAuth, resultando en un estado `null` que causaba un redirect inmediato al login y cancelaba el flujo de OAuth.

**Solución:** Se reestructuró el `AuthContext` para priorizar siempre credenciales almacenadas en `localStorage`/`sessionStorage` antes de intentar leer el resultado de OAuth. Se añadió un timeout de espera explícito antes de iniciar el redirect.

**Commits:** `f3aed24`, `0fce703`, `cba6bc6`, `70fe326`

### Problema 3 — Firebase Admin SDK para operaciones de crédito

La SDK cliente de Firebase no permite que un usuario modifique sus propios datos de crédito (por políticas de seguridad correctas). Esto bloqueaba los webhooks de Stripe (que necesitan escribir créditos comprados en Firebase desde el servidor).

**Solución:** Se integró el **Firebase Admin SDK** en Flask usando `FIREBASE_SERVICE_ACCOUNT_JSON` como secreto de entorno. El Admin SDK tiene permisos privilegiados y permite al backend escribir en cualquier path de Firebase Realtime Database sin restricciones de reglas de seguridad.

**Commits:** `f4b0c52`, `745a0c1`

---

## ADR-012: Verificación de Email en Dos Pasos y Bloqueo de Dominios Desechables

### Contexto
En las primeras versiones, cualquier email podía registrarse en CORAMA, incluyendo emails temporales de servicios como Mailinator o Guerrilla Mail, que se usaban para crear cuentas de prueba y evadir el sistema de créditos.

### Implementación
1. **Bloqueo de dominios desechables:** Se añadió una lista de dominios de email temporales bloqueados durante el registro (`459c469` — *"Block disposable/temporary email domains during signup"*).
2. **Verificación OTP de 2 pasos:** Se implementó un flujo de registro en 2 pasos: el usuario ingresa su email, recibe un código OTP de 6 dígitos por correo (SMTP + Gmail), y solo después puede completar el registro. Esto asegura que el email es válido y controlado por el usuario.
3. **Fix de bypass OTP:** Se detectó que un usuario podía navegar directamente a la URL `/verify-email` después del primer paso, saltándose la verificación. Se bloqueó el acceso directo a esa ruta sin estado de sesión previo.

**Commits:** `e63f743`, `11cb7fe`, `670143a`

---

## ADR-013: Sistema de Pagos Stripe con Protección de Idempotencia

### Contexto
CORAMA usa un sistema de créditos para las funciones premium (generación de propuestas, análisis de contratos, etc.). Los créditos se compran a través de Stripe Checkout.

### Problema — Duplicación de Créditos
En casos de redirección lenta o doble-click del usuario, el webhook de Stripe podía ser procesado más de una vez, resultando en créditos duplicados añadidos a la cuenta del usuario.

### Solución — Idempotency Keys
Se implementó protección de idempotencia en dos niveles:
1. **Stripe API:** Cada llamada a la API de Stripe incluye una `idempotency_key` única por transacción, previniendo cargos duplicados a nivel de Stripe.
2. **Backend Flask:** Se implementó un registro de `event_id` de webhooks procesados en Firebase. Antes de añadir créditos, el backend verifica si el evento ya fue procesado. Si es así, descarta el webhook silenciosamente.

**Commits:** `f1e1c5c`, `9570c18`

---

## ADR-014: Generación de PDF del Cliente (jsPDF + html2canvas)

### Contexto
CORAMA genera archivos PDF de los resultados de "Top Five Contracts" para que los usuarios puedan descargar reportes de sus mejores oportunidades. La implementación original abría el cuadro de "Imprimir" del navegador.

### Problema
El diálogo de impresión del navegador no es controlable programáticamente: el usuario podía cambiar configuraciones, lo que generaba PDFs inconsistentes en formato y estilo.

### Solución
Se integró la generación de PDFs completamente en el cliente usando **jsPDF** + **html2canvas**:
1. `html2canvas` renderiza el componente React a un canvas nativo del navegador (captura pixel-perfect del DOM, incluyendo estilos CSS, colores de marca, y logos).
2. `jsPDF` toma ese canvas y lo embebe en un archivo PDF descargable.

**Ventajas:** El PDF generado es idéntico al visual que ve el usuario en pantalla, con colores de marca `#0B2C48` y `#99C8CA`, sin depender del comportamiento del navegador.

**Commits:** `fb952e8` — *"Change Print Results to generate PDF with all contracts using jspdf and html2canvas"*

---

## ADR-015: Internacionalización (i18n) — Traducción al Español

### Contexto
La Illinois Hispanic Chamber of Commerce atiende principalmente a empresas hispanas y latinas. Una porción significativa de los usuarios prefiere operar la plataforma en español.

### Implementación
Se implementó un sistema de internacionalización que cubre todas las páginas post-login:
- `CapabilityBuilder`, `Support`, `GetMoreCredits`, `AIAssistant`, `ProposalAssistant`, `ProposalAssistantAnalysis`.
- Traducción de etiquetas de formularios, mensajes de estado, botones y textos de error.
- Corrección tipográfica de acentos en todos los textos en español (á, é, í, ó, ú, ñ).
- Traducción de labels del resumen de propuestas (Role/Hours/Rate/Cost → Rol/Horas/Tarifa/Costo).

**Commits:** `62ea7c7`, `648f72d`, `a7dc5c2`
