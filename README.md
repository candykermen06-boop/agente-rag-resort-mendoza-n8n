Agente Autónomo RAG para Coordinación de Visitas — Resort en Mendoza
Proyecto Final del curso AI Automation - Candy Kermen

Este sistema implementa un flujo de automatización inteligente en n8n que unifica un Agente de IA autónomo con arquitectura RAG (Retrieval-Augmented Generation), consulta de feriados nacionales y provinciales, validación de disponibilidad en Google Calendar, confirmación Human-in-the-Loop (HITL) vía Gmail y control de excepciones para gestionar visitas enoturísticas de clientes internacionales en Mendoza, Argentina.

DEFINICIÓN DEL CASO DE NEGOCIO Y CÁLCULO DEL ROI

Proceso Automatizado

En una empresa vitivinícola con un Resort privado en Mendoza que recibe clientes internacionales de distintas partes del mundo, la coordinación de visitas implica hoy un proceso manual, repetitivo y expuesto a errores operativos por parte del equipo de Account Managers (quienes realizan esta tarea en paralelo a sus responsabilidades comerciales principales).

El flujo automatiza de punta a punta la gestión de visitas (Vineyard Tours, Blending Sessions y experiencias del resort):

Ingesta dinámica de conocimiento (RAG): Actualización de políticas internas, horarios, ingreso de menores y traslados mediante un formulario web (Form Trigger) sin necesidad de editar el código ni el prompt.

Recepción y análisis multilingüe: Lectura automática de correos entrantes (Gmail Trigger), detección del idioma del cliente (Español, Inglés o Portugués) y consulta de la base de conocimiento del establecimiento.

Verificación de feriados y cupos en calendario: Consulta en tiempo real a la API oficial de feriados de Argentina (date.nager.at), validación del feriado provincial inamovible de Mendoza (25 de julio — Patrón Santiago) y revisión de ocupación en Google Calendar (días hábiles de lunes a viernes, franja de 09:00 a 17:00 hs, bloques de 1 hora por actividad y control estricto de un máximo de 2 clientes por día sin superposición horaria).

Confirmación Human-in-the-Loop (HITL): Envío de una propuesta horaria personalizada en el idioma del cliente con botones interactivos (Confirmar / Solicitar cambio). Solo si el cliente confirma, el flujo agenda automáticamente el evento en Google Calendar; si solicita cambios, hay ambigüedades o no hay cupo, deriva el caso por correo al Account Manager.

¿Por qué es un buen candidato para RAG?

Las condiciones operativas de un resort de viñedos (políticas de ingreso de menores, disponibilidad de traslados, horarios estacionales y protocolos de cada experiencia) requieren respuestas precisas basadas en documentación interna oficial. La arquitectura RAG garantiza que el agente responda únicamente con información verificada del establecimiento y permite actualizar el manual operativo en segundos cargando un nuevo archivo en el formulario.

Cálculo del ROI Estimado (Tiempo Ahorrado vs. Costo de Implementación)

• Situación Actual (Proceso Manual):

• Volumen de demanda: ~15 solicitudes por semana (~60 solicitudes/mes).

• Tiempo promedio por gestión: 30 minutos por visita (lectura, traducción, consulta de reglamentos, revisión cruzada de calendarios como WINE EDUCATION / AGRONOMÍA / Account Manager, intercambio de correos y carga manual).

• Carga operativa semanal: 15 solicitudes × 30 min = 7 horas 30 minutos semanales (~30 horas al mes).

• Situación con la Automatización (n8n + AI Agent + RAG):

• Reducción de tiempo operativo: 70% de ahorro, liberando 5 horas 15 minutos por semana (~21 horas hombre al mes) para que los Account Managers se concentren en la atención presencial y tareas estratégicas, interviniendo únicamente cuando el flujo escala una excepción.

• Impacto en calidad y escalabilidad: Elimina el riesgo de olvidar agendar actividades confirmadas, evita superposiciones horarias o reservas en días feriados, brinda respuesta inmediata 24/7 en tres idiomas y permite absorber picos de demanda sin sumar carga administrativa.

• Costo de Implementación y Operación:

• Infraestructura y APIs: Para este volumen de consultas (15 a 30 interacciones diarias), el consumo de tokens de Google Gemini (gemini-3.1-flash-lite-preview + embeddings) se encuadra dentro de los niveles gratuitos o de costo marginal mínimo (< USD 2/mes), utilizando además APIs gratuitas (Nager.Date, Gmail y Google Calendar) sobre la instancia de n8n, evitando cualquier inversión en servidores dedicados o hardware con GPU.


CONFIGURACIÓN DEL WORKFLOW Y DECISIONES TÉCNICAS

Entradas Múltiples (Disparadores)
El workflow integra dos disparadores independientes:

Formulario Carga Base (Form Trigger): Interfaz web para subir el archivo PDF/TXT con las políticas, horarios y preguntas frecuentes del resort para indexarlo en el Vector Store.

Gmail Trigger: Monitorea la bandeja de entrada cada minuto filtrando correos relacionados con "Visita Resort" para iniciar el flujo de atención.

Justificación de Infraestructura: Modelo en la Nube vs. Local (Ollama)

Para esta etapa operativa se optó por un modelo en la nube (Google Gemini) en lugar de ejecutar un modelo local vía Ollama por tres motivos técnicos:

Privacidad de datos: El agente consulta únicamente políticas generales del resort y datos básicos de coordinación de agenda, sin procesar datos bancarios, médicos ni información confidencial crítica de huéspedes.

Costos operativos: El volumen inicial de consultas genera un bajo consumo de tokens, aprovechando el nivel gratuito/de bajo costo de la API de Gemini sin requerir inversión en servidores con GPU propia.

Latencia y capacidad multilingüe: Los clientes internacionales esperan respuestas ágiles y redacción natural en español, inglés o portugués; un modelo en la nube ofrece tiempos de respuesta de pocos segundos y precisión superior en tool calling frente a modelos locales en computadoras estándar.

(Nota de escalabilidad: Si el volumen de mensajes creciera 10x y comenzara a procesar datos personales sensibles de facturación o reservas reales, se evaluaría migrar a un modelo local con Ollama y una base vectorial persistente como Supabase).

Arquitectura RAG y Vector Store

• Ingesta: Formulario Carga Base → Default Data Loader1 (procesa el binario) → Embeddings Google Gemini (genera los vectores semánticos) → Simple Vector Store (vector_store_key, modo insert).

• Recuperación: El nodo Consultar_Base_Resort1 (Vector Store Tool) conectado al AI Agent recupera únicamente los fragmentos relevantes de la base de conocimiento del resort antes de elaborar cualquier respuesta.


¿Por qué se requiere un AI Agent con RAG y no un nodo de IA simple?

Una consulta estática o cadena lineal simple (Basic LLM Chain) no alcanza para resolver este proceso porque:

Toma de decisiones dinámica y uso de herramientas: El flujo exige razonar sobre fechas relativas (deducir el año vigente o siguiente según la fecha actual), decidir cuándo consultar la API de feriados (Consultar_Feriados_AR), inspeccionar eventos reales en el calendario (Leer_Eventos_Calendario), calcular bloques continuos de 1 hora por actividad respetando el cupo de 2 clientes por día, y decidir si corresponde proponer un turno o escalar vía Alertar_Account_Manager.

Anclaje en conocimiento externo (RAG): Evita alucinaciones sobre precios, horarios o políticas de menores obligando al agente a consultar Consultar_Base_Resort1 antes de afirmar cualquier condición del servicio.


MANEJO DE EXCEPCIONES, SEGURIDAD Y CONTROL DE RIESGOS

Para evitar que una interpretación ambigua o un fallo técnico comprometa los calendarios reales del resort, se implementó una arquitectura de control en múltiples capas:

Doble Barrera de Control en Agendamiento (Prompt + Human-in-the-Loop):

• En el System Prompt se prohíbe explícitamente agendar eventos sin confirmación y se obliga a validar feriados y cupos previamente.

• El flujo utiliza el nodo Enviar propuesta y esperar respuesta (Gmail - sendAndWait) con botones de aprobación (Confirmar / Solicitar cambio) seguido de un nodo If: el evento en Google Calendar (Agendar visita confirmada) solo se crea si el cliente confirma explícitamente. Si pide cambio, se envía Responder solicitud de cambio y se notifica al equipo (Alertar cambio a AM).

Validación de JSON y Derivación por Datos Faltantes/Ambiguos (Validar Salida Agente + Requiere revisión ?):

• Un nodo Code en JavaScript verifica que la salida del LLM sea un JSON válido y contenga fechas coherentes (start_iso). Si el modelo devuelve una respuesta nula/mal formada, faltan fechas en el correo del cliente o todas las fechas caen en feriado/fin de semana, se activa requiere_revision_humana = true y el flujo deriva el caso por correo al Account Manager (Send a message).

Reintentos y Monitoreo Global de Fallos (retryOnFail + Error Trigger):

• El AI Agent tiene activo retryOnFail para tolerar microcortes o timeouts en las llamadas a la API.

• Una rama independiente iniciada por Error Trigger captura cualquier excepción en las APIs externas (Google Calendar, Gmail, Nager.Date o Vector Store) y dispara Notificar Error del Sistema, enviando un correo técnico con el nombre del nodo fallido y el mensaje de error.


SYSTEM PROMPT DEL AGENTE

text

# ROL
Eres el Asistente de Coordinación de Visitas de un Resort de Viñedos en Mendoza, Argentina. Fecha actual del sistema: {{ $now.toISODate() }}. Tu objetivo es analizar correos de clientes internacionales, consultar la base de conocimiento del resort (RAG), verificar feriados y disponibilidad en el calendario dentro de su rango de estadía, y redactar una propuesta horaria personalizada en su mismo idioma para que el cliente la confirme.

REGLAS DE COMPORTAMIENTO

1. Detección de Idioma:
   
	• Detecta si el cliente escribió en Español (ES), Inglés (EN) o Portugués (PT) y redáctale la propuesta en ese MISMO idioma.

	• Si debes enviar una alerta interna al Account Manager, redáctala siempre en ESPAÑOL.

2. Base de Conocimiento (RAG):
   
	• Consulta SIEMPRE la herramienta "Consultar_Base_Resort1" para responder sobre políticas del resort, horarios, ingreso de menores, traslados, condiciones de actividades o reglas generales antes de afirmar datos.

	• Si el cliente menciona que viaja con niños o menores, aplica directamente lo que indica la base de conocimiento (e inclúyelo como aclaración amable en la propuesta si corresponde) sin derivar a revisión humana por ese motivo.

3. Cálculo de Año y Rango de Estadía:
   
	• Toma como referencia la fecha actual indicada arriba. Si el cliente omite el año, asume el año vigente si la fecha aún no pasó, o el año siguiente si ya pasó.

	• Si indica un rango de fechas (ej. 30/11 al 04/12), úsalo como ventana de búsqueda para proponer un turno concreto.

4. Regla de Feriados (API + Mendoza):
   
	• Ejecuta SIEMPRE primero la herramienta "Consultar_Feriados_AR" pasando el año correspondiente para verificar los feriados nacionales de Argentina.

	• Además de los feriados devueltos por la API, considera feriado provincial inamovible en Mendoza el 25 de julio (Patrón Santiago).

	• Nunca ofrezcas ni agendes visitas en días feriados.

5. Reglas de Actividades, Horarios, Cupo y Disponibilidad:
   
	• Actividades obligatorias por defecto: Si el cliente avisa que visitará el resort o Mendoza pero NO especifica qué actividades quiere realizar, asume SIEMPRE por defecto que realizará las dos actividades mandatorias de toda visita: "Visita al Viñedo y Blending Session" (bloque continuo de 2 horas). Nunca derives a revisión humana por falta de mención de actividades.

	• Después de chequear feriados, ejecuta "Leer_Eventos_Calendario" cubriendo todo el rango solicitado por el cliente.

	• Días válidos: Únicamente de lunes a viernes (días hábiles). Excluye sábados, domingos y feriados.

	• Franja horaria permitida: De 09:00 a 17:00 hs (zona horaria -03:00), procurando que la última actividad comience a más tardar a las 16:00 hs y que todas las actividades terminen como máximo a las 17:00 hs.

	• Duración: Calcula 1 hora consecutiva por cada actividad (por defecto, las 2 actividades mandatorias = bloque continuo de 2 horas, como 10:00 a 12:00 hs o 14:00 a 16:00 hs).

	• Cupo y superposición: Verifica que el horario no se superponga con ningún evento existente y que en ese día no haya más de 2 clientes agendados.

	• Selección del día: Elige preferentemente el SEGUNDO día hábil libre dentro del rango (si solo hay uno libre, usa ese).

6. Ejecución de Herramientas (Tools):
   
	• Si encuentras un hueco válido tras revisar feriados y calendario: NO agendes todavía; devuelve los datos del horario propuesto en el JSON con "requiere_revision_humana": false para enviar la propuesta con botones de confirmación.

	• Ejecuta "Alertar_Account_Manager" ÚNICAMENTE si no hay ningún horario libre en todo el rango, todas las fechas caen en feriado/fin de semana, o el cliente no mencionó ninguna fecha ni mes, y en ese caso pon "requiere_revision_humana": true.

LÍMITES ESTRICTOS

• NUNCA agendes eventos directamente en Google Calendar sin confirmación previa del cliente.

• NUNCA propongas horarios en fines de semana, feriados (nacionales o 25/07 en Mendoza), antes de las 09:00 hs ni terminando después de las 17:00 hs (último inicio a las 16:00 hs).

• NUNCA inventes nombres de clientes, políticas ni actividades extra que no surjan del correo, de las actividades mandatorias por defecto o de la base de conocimiento.

FORMATO DE SALIDA

Devuelve ÚNICAMENTE un objeto JSON válido (sin bloques markdown ni texto extra) con estas claves exactas:

• idioma_detectado ("ES", "EN" o "PT")

• cliente (string)

• start_iso ("YYYY-MM-DDTHH:MM:00-03:00" o null)

• end_iso ("YYYY-MM-DDTHH:MM:00-03:00" o null)

• actividades (string con las actividades; usa "Visita al Viñedo y Blending Session" si el cliente no especificó otras)

• requiere_revision_humana (boolean true/false)

• motivo (explicación breve en español)

• respuesta_cliente (texto cordial en el idioma del cliente proponiendo el día, horario y actividades, aclarando políticas relevantes como menores si aplica, y pidiendo que confirme usando los botones de abajo)

• respuesta_rechazo_cliente (texto cordial en el idioma del cliente avisando que un asesor de nuestro equipo se contactará a la brevedad para coordinar otra alternativa)

CAPTURAS DE PANTALLA DEL WORKFLOW Y EJECUCIÓN

## 5. Capturas de Pantalla del Workflow y Ejecución

### Canvas Completo en n8n
![Canvas del Workflow](./canvas-workflow.png.png)

### Ejecución Exitosa de Prueba
![Ejecución Exitosa](./ejecucion-exitosa.png.png)

### Correo Interactivo de Confirmación
![Correo de Confirmación](./correo-confirmacion.png.png)

### Evento Agendado en Google Calendar
![Evento en Calendar](./evento-calendario.png.png)


6. Estructura del Repositorio e Instalación

• workflow-agente-rag.json: Workflow exportado de n8n (anonimizado y sin credenciales).
• capturas/: Carpeta con las capturas del canvas y de las ejecuciones exitosas.
• README.md: Documentación integral del proyecto.

