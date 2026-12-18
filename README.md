# 🍷 Agente Autónomo RAG para Coordinación de Visitas — Resort de Viñedos (Mendoza)

Este proyecto implementa un flujo de automatización inteligente en **n8n** diseñado para gestionar de forma autónoma las solicitudes de visitas de clientes internacionales en un resort de viñedos ubicado en Mendoza, Argentina.

El sistema combina **Generación Aumentada por Recuperación (RAG)** con **Google Gemini**, verificación de feriados nacionales y provinciales, control de disponibilidad en **Google Calendar**, un esquema de aprobación **Human-in-the-Loop (HITL)** vía **Gmail** y monitoreo de errores.

---

## 🚀 Funcionalidades Principales

* **Ingesta de Base de Conocimiento (RAG):** Formulario web integrado (`Form Trigger`) que permite cargar documentos con políticas, horarios, ingreso de menores, traslados y actividades del resort para vectorizarlos e indexarlos en memoria (`Simple Vector Store` + `Embeddings Google Gemini`).
* **Atención Multilingüe Automática:** Detecta el idioma del correo entrante (**Español, Inglés o Portugués**) y redacta las propuestas de horarios y respuestas en el mismo idioma del cliente, manteniendo las alertas internas al equipo en español.
* **Validación de Feriados y Reglas de Negocio:**
  * Consulta en tiempo real la API pública de feriados nacionales de Argentina (`date.nager.at`) y contempla el feriado provincial inamovible de Mendoza (**25 de julio — Patrón Santiago**).
  * Filtra días hábiles (lunes a viernes), franja horaria permitida (09:00 a 17:00 hs, GMT-3), duración de 1 hora por actividad y cupo máximo de 2 clientes por día sin superposición horaria.
* **Flujo Human-in-the-Loop (HITL):**
  * **Confirmación del cliente:** Envía un correo interactivo (`Send and Wait`) con botones de *Confirmar* o *Solicitar cambio*. Solo agenda el evento en Google Calendar cuando el cliente confirma.
  * **Escalado al Account Manager:** Si no hay disponibilidad en el rango solicitado, si el cliente solicita modificaciones o si falta información crítica, deriva el caso automáticamente por correo al equipo comercial.
* **Validación de Salida y Manejo de Errores:** Incluye un nodo `Code` para validar el JSON estructurado del agente y una rama dedicada con `Error Trigger` que notifica fallos técnicos por correo.

---

## 🏗️ Arquitectura del Workflow

El flujo está dividido en tres bloques operativos:

1. **Bloque 1: Carga e Indexación RAG**
   * `Formulario Carga Base` → `Default Data Loader` + `Embeddings Google Gemini` → `Simple Vector Store` (modo *insert*).
2. **Bloque 2: Procesamiento Inteligente y Decisión**
   * `Gmail Trigger` (filtra correos con asunto/contenido `"Visita Resort"`) → `AI Agent` (impulsado por `Google Gemini Chat Model`).
   * **Herramientas (Tools) conectadas al Agente:**
     * `Consultar_Base_Resort1` (Vector Store Retriever para políticas y servicios).
     * `Consultar_Feriados_AR` (HTTP Request Tool a Nager.Date API).
     * `Leer_Eventos_Calendario` (Google Calendar Tool para verificar ocupación).
     * `Alertar_Account_Manager` (Gmail Tool para derivaciones inmediatas).
   * `Validar Salida Agente` (nodo Code en JavaScript que sanitiza el JSON) → Bifurcación `Requiere revisión ?`:
     * **Camino automático:** `Enviar propuesta y esperar respuesta` (`sendAndWait`) → `If` (¿Aprobado?) → `Agendar visita confirmada` (Google Calendar) o `Responder solicitud de cambio` + `Alertar cambio a AM`.
     * **Camino de revisión manual:** Notifica al Account Manager con el motivo del escalado.
3. **Bloque 3: Tolerancia a Fallos**
   * `Error Trigger` → `Notificar Error del Sistema` (envía por Gmail el nombre del nodo fallido y el mensaje de error).

---

## 🛠️ Requisitos y Configuración

Para ejecutar este workflow en tu propia instancia de **n8n**, seguí estos pasos:

1. **Importar el flujo:**
   * Descargá el archivo `workflow-resort-mendoza.json` de este repositorio.
   * En n8n, creá un nuevo workflow, hacé clic en el menú superior derecho (`...`) → **Import from File** y seleccioná el JSON.
2. **Configurar Credenciales:**
   * **Google Gemini (PaLM) API:** Vinculá tu API Key en los nodos `Google Gemini Chat Model`, `Google Gemini Chat Model1` y `Embeddings Google Gemini`.
   * **Gmail OAuth2:** Conectá tu cuenta en `Gmail Trigger` y en los nodos de envío/herramientas de Gmail.
   * **Google Calendar OAuth2:** Conectá tu cuenta en `Leer_Eventos_Calendario` y `Agendar visita confirmada`, y seleccioná el calendario destino en el desplegable.
3. **Personalizar destinatarios internos:**
   * Reemplazá `tu-email@ejemplo.com` por el correo real del Account Manager o administrador en los nodos de notificación interna (`Alertar_Account_Manager`, `Send a message`, `Alertar cambio a AM` y `Notificar Error del Sistema`).
4. **Cargar la Base de Conocimiento:**
   * Ejecutá el nodo `Formulario Carga Base` (o abrí su URL de producción/prueba) y subí el archivo PDF/TXT con la información del resort antes de activar el `Gmail Trigger`.

---

## 📂 Estructura del Repositorio

```text
├── workflow-resort-mendoza.json   # Archivo exportado del flujo completo de n8n
└── README.md                      # Documentación técnica y guía de despliegue
```
