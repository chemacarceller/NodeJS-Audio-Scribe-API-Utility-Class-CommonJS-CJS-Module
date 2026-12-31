# NodeJS-Audio-Scribe-API-Utility-Class-CommonJS-CJS-Module

# 🎙️ AudioScribe REST API

An asynchronous Node.js + Express REST API designed to handle audio file uploads and GPU-accelerated speech-to-text transcription with speaker diarization. 

It uses an in-memory FIFO job queue and a polling architecture (`HTTP 202 Accepted`) to prevent HTTP 504 Gateway Timeouts on long audio recordings. It supports two execution backends: a local Python subprocess or a remote FastAPI microservice.

---

## ✨ Key Features

* **Asynchronous Job Queue:** Processes audio files sequentially via an internal promise queue (up to 10 concurrent/queued jobs) so the server stays responsive.
* **Dual Execution Mode:** Seamlessly switch between spawning a local Python script (`./.venv/bin/python`) or sending requests to an external FastAPI container.
* **Speaker Diarization Formatting:** Automatically maps speaker tags (`SPEAKER_00`, `SPEAKER_01`) to custom names and formats segments into readable dialogue with timestamps.
* **Job Cancellation:** Supports aborting both queued and actively running jobs (`SIGKILL` for local processes or `AbortController` for HTTP requests).
* **Automatic Cleanup:** Deletes processed audio files immediately after completion/abortion, purges expired job results from memory after 30 minutes, and removes orphaned uploads older than 24 hours.

---

## 🏗️ Architecture & Workflow

To prevent reverse proxies (like Nginx or Cloudflare) from dropping long-running HTTP connections with a `504 Gateway Timeout`, the API decouples file ingestion from GPU processing using a **3-step asynchronous polling pattern**:

```mermaid
sequenceDiagram
    autonumber
    actor Client
    participant API as Node.js Express API
    participant Queue as In-Memory FIFO Queue
    participant Worker as Python Script / FastAPI

    Note over Client, API: Step 1: File Upload
    Client->>API: POST /upload-audio (multipart/form-data)
    API-->>Client: 200 OK { filename }

    Note over Client, Queue: Step 2: Job Enqueuing
    Client->>API: POST /transcribe { filename, language, speakers }
    API->>Queue: Push job (status: "queued")
    API-->>Client: 202 Accepted { jobId, queuePosition }

    Note over Queue, Worker: Background Processing
    Queue->>Worker: Execute next job in line (status: "processing")
    
    Note over Client, API: Step 3: Status Polling
    loop Every few seconds
        Client->>API: GET /status/:jobId
        API-->>Client: 200 OK { status: "queued" | "processing" }
    end

    Worker-->>Queue: Return JSON segments
    Queue->>API: Format dialogue & delete temp audio file
    Client->>API: GET /status/:jobId
    API-->>Client: 200 OK { status: "completed", transcription, raw }
```

### Lifecycle Breakdown
1. **Upload (`POST /upload-audio`):** Multer validates the MIME type/extension and streams the audio file (up to 100 MB) into `uploads/`, returning a unique server-generated `filename`.
2. **Enqueue (`POST /transcribe`):** The server registers a UUID-backed job in memory (`#jobs` Map), appends the task to the sequential promise chain (`#queue`), and immediately replies with `202 Accepted` and a `jobId`.
3. **Background Execution & Polling (`GET /status/:jobId`):** While the worker processes one audio file at a time (either via child process `spawn` or `fetch` with automatic retries to FastAPI), the client polls the status endpoint. Once finished, the temporary audio file is unlinked from disk and the formatted result remains cached in memory for **30 minutes**.

---

## 💻 Client Integration Example (JavaScript `fetch`)

Below is a complete frontend/client example showing how to upload an audio file, enqueue the transcription job, and poll `/status/:jobId` until completion:

```javascript
async function transcribeAudio(file, options = {}) {
  const {
    baseUrl = 'http://localhost:3000',
    language = 'en',
    speaker00 = 'Interviewer',
    speaker01 = 'Guest',
    pollIntervalMs = 3000
  } = options;

  // 1. Upload the audio file
  const formData = new FormData();
  formData.append('audioFile', file);

  const uploadRes = await fetch(`${baseUrl}/upload-audio`, {
    method: 'POST',
    body: formData
  });
  if (!uploadRes.ok) throw new Error((await uploadRes.json()).error || 'Upload failed');
  const { filename } = await uploadRes.json();

  // 2. Enqueue the transcription job
  const startRes = await fetch(`${baseUrl}/transcribe`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ filename, language, speaker00, speaker01 })
  });
  if (!startRes.ok) throw new Error((await startRes.json()).error || 'Failed to start job');
  const { jobId } = await startRes.json();

  // 3. Poll for job status until completed, failed, or aborted
  while (true) {
    await new Promise((resolve) => setTimeout(resolve, pollIntervalMs));

    const statusRes = await fetch(`${baseUrl}/status/${jobId}`);
    if (!statusRes.ok) throw new Error((await statusRes.json()).error || 'Status check failed');

    const data = await statusRes.json();

    if (data.status === 'completed') {
      return {
        transcription: data.transcription,
        raw: data.raw
      };
    }

    if (data.status === 'failed') {
      throw new Error(data.error || 'Transcription failed');
    }

    if (data.status === 'aborted') {
      throw new Error('Transcription was aborted');
    }

    console.log(`Status: ${data.status} | Queue position: ${data.queuePosition}`);
  }
}

// Usage with an <input type="file" id="audioInput" />
document.getElementById('audioInput')?.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  if (!file) return;

  try {
    const result = await transcribeAudio(file, { language: 'en' });
    console.log('Formatted Dialogue:\n', result.transcription);
  } catch (err) {
    console.error('Error:', err.message);
  }
});
```

---

## ⚙️ Environment Variables

Create a `.env` file in your project root and configure the following variables depending on your execution mode:

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `TRANSCRIPTION_MODE` | No | `Local` | Set to `FastAPI` to use the remote HTTP microservice. Any other value spawns the local Python script. |
| `SPARK_WHISPER_URL` | If `FastAPI` | - | Full endpoint URL of your FastAPI Whisper service (e.g., `http://localhost:8000/transcribe`). |
| `SPARK_API_KEY` | If `FastAPI` | - | API key sent in the `X-API-Key` header when calling the FastAPI service. |

### Local Mode Requirements
If `TRANSCRIPTION_MODE` is not set to `FastAPI`, the controller expects:
* A Python virtual environment at `./.venv/bin/python`.
* A transcription script at `python/transcribe.py` that accepts positional arguments: `<audioPath> <language> <speaker00> <speaker01>` and prints a valid JSON object containing a `segments` array to `stdout`.

---

## 🚀 API Endpoints

### 1. Upload Audio File
Uploads an audio file to the server's temporary `uploads/` directory.

* **Endpoint:** `POST /upload-audio`
* **Content-Type:** `multipart/form-data`
* **Form Field:** `audioFile` (Max size: **100 MB**)
* **Allowed Formats:** `.mp3`, `.wav`, `.m4a`, `.ogg`, `.webm`, `.flac`, `.aac`, `.mp4` (or valid `audio/*` MIME types)

#### Example Request (`cURL`)
```bash
curl -X POST http://localhost:3000/upload-audio \
  -F "audioFile=@/path/to/interview.mp3"
```

#### Responses
* **200 OK**
```json
{
  "message": "Audio uploaded successfully",
  "filename": "1767204300123-482910482.mp3"
}
```
* **400 Bad Request:** Invalid file type, file too large (>100 MB), or missing `audioFile` field.

---

### 2. Start Transcription Job
Enqueues an uploaded audio file for asynchronous transcription.

* **Endpoint:** `POST /transcribe`
* **Content-Type:** `application/json`

#### Request Body

| Parameter | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `filename` | `string` | **Yes** | - | The `filename` returned by `/upload-audio`. |
| `language` | `string` | No | `"es"` | ISO language code. Allowed values: `es`, `en`, `de`, `fr`. |
| `speaker00` | `string` | No | `"SPEAKER_00"` | Custom label for the first speaker (max 50 chars). |
| `speaker01` | `string` | No | `"SPEAKER_01"` | Custom label for the second speaker (max 50 chars). |

#### Example Request (`cURL`)
```bash
curl -X POST http://localhost:3000/transcribe \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "1767204300123-482910482.mp3",
    "language": "en",
    "speaker00": "Interviewer",
    "speaker01": "Guest"
  }'
```

#### Responses
* **202 Accepted**
```json
{
  "success": true,
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "queued",
  "queuePosition": 1
}
```
* **400 Bad Request:** `filename` missing from body.
* **404 Not Found:** Audio file not found on the server.
* **429 Too Many Requests:** Queue has reached its limit of 10 pending/active jobs.

---

### 3. Check Job or Queue Status
Polls the progress of a specific transcription job or retrieves general queue metrics.

* **Endpoint:** `GET /status/:jobId?` *(also accepts `?jobId=...` as a query parameter)*

#### Example Request (Specific Job)
```bash
curl http://localhost:3000/status/550e8400-e29b-41d4-a716-446655440000
```

#### Responses
* **200 OK (Queued / Processing)**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "processing",
  "queuePosition": 0
}
```
* **200 OK (Completed)**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "completed",
  "queuePosition": 0,
  "transcription": "[00:00] Interviewer : Welcome to the show.\n[00:03] Guest : Thanks for having me!\n",
  "raw": {
    "segments": [
      { "start": 0.0, "end": 2.8, "speaker": "SPEAKER_00", "text": "Welcome to the show." },
      { "start": 3.1, "end": 5.0, "speaker": "SPEAKER_01", "text": "Thanks for having me!" }
    ]
  }
}
```
* **200 OK (Failed)**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "failed",
  "queuePosition": 0,
  "error": "The transcription service is temporarily unavailable. Please try again.",
  "retryable": true
}
```
* **200 OK (Global Queue Status - No `jobId` provided)**
```json
{
  "activeFile": "1767204300123-482910482.mp3",
  "pendingJobs": 2
}
```
* **404 Not Found:** Job ID does not exist or has expired (TTL: 30 minutes after completion).

---

### 4. Abort Transcription Job
Cancels a queued job or terminates an actively running transcription.

* **Endpoint:** `POST /abort`
* **Content-Type:** `application/json`

#### Request Body
Provide either `jobId` *(preferred)* or `filename`:
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000"
}
```

#### Responses
* **200 OK**
```json
{
  "success": true,
  "message": "Transcription aborted."
}
```
* **404 Not Found:** No active or queued job matching the provided identifier.



========================================================================================



# 🎙️ AudioScribe REST API

API REST asíncrona desarrollada en Node.js y Express para la subida de archivos de audio y su transcripción acelerada por GPU con diarización de hablantes.

Implementa una cola de trabajos en memoria (FIFO) y un patrón de consulta por *polling* (`HTTP 202 Accepted`) para evitar errores de tiempo de espera (`504 Gateway Timeout`) en audios de larga duración. Soporta dos modos de ejecución: un subproceso local en Python o un microservicio externo en FastAPI.

---

## ✨ Características Principales

* **Cola de Trabajos Asíncrona:** Procesa los audios de forma secuencial mediante una cola interna de promesas (máximo 10 trabajos activos/en cola) sin bloquear el servidor.
* **Modo Dual de Ejecución:** Alterna fácilmente entre ejecutar un script local de Python (`./.venv/bin/python`) o enviar las peticiones a un contenedor FastAPI remoto.
* **Formateo de Diálogo y Hablantes:** Asigna nombres personalizados a las etiquetas de hablantes (`SPEAKER_00`, `SPEAKER_01`) y formatea la salida con marcas de tiempo.
* **Cancelación en Tiempo Real:** Permite abortar trabajos tanto en cola como en ejecución (`SIGKILL` para procesos locales o `AbortController` para peticiones HTTP).
* **Limpieza Automática:** Elimina los archivos temporales al finalizar o cancelar un trabajo, purga los resultados en memoria tras 30 minutos y borra archivos huérfanos con más de 24 horas de antigüedad.

---

## 🏗️ Arquitectura y Flujo de Ejecución

Para evitar que los proxies inversos (como Nginx o Cloudflare) corten conexiones HTTP de larga duración con un error `504 Gateway Timeout`, la API desacopla la subida del archivo del procesamiento en GPU mediante un **flujo asíncrono de 3 pasos con *polling***:

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant API as Node.js Express API
    participant Cola as Cola FIFO en Memoria
    participant Worker as Script Python / FastAPI

    Note over Cliente, API: Paso 1: Subida de archivo
    Cliente->>API: POST /upload-audio (multipart/form-data)
    API-->>Cliente: 200 OK { filename }

    Note over Cliente, Cola: Paso 2: Encolado del trabajo
    Cliente->>API: POST /transcribe { filename, language, speakers }
    API->>Cola: Añade trabajo (status: "queued")
    API-->>Cliente: 202 Accepted { jobId, queuePosition }

    Note over Cola, Worker: Procesamiento en segundo plano
    Cola->>Worker: Ejecuta el siguiente turno (status: "processing")
    
    Note over Cliente, API: Paso 3: Consulta de estado (Polling)
    loop Cada pocos segundos
        Cliente->>API: GET /status/:jobId
        API-->>Cliente: 200 OK { status: "queued" | "processing" }
    end

    Worker-->>Cola: Devuelve segmentos en JSON
    Cola->>API: Formatea diálogo y borra audio temporal
    Cliente->>API: GET /status/:jobId
    API-->>Cliente: 200 OK { status: "completed", transcription, raw }
```

### Desglose del Ciclo de Vida
1. **Subida (`POST /upload-audio`):** Multer valida la extensión/MIME y guarda el audio (máx. 100 MB) en `uploads/`, devolviendo un `filename` único generado por el servidor.
2. **Encolado (`POST /transcribe`):** El servidor registra el trabajo con un UUID en memoria (`Map #jobs`), encadena la tarea en la cola secuencial de promesas (`#queue`) y responde al instante con `202 Accepted` y su `jobId`.
3. **Procesamiento y *Polling* (`GET /status/:jobId`):** Mientras el *worker* procesa los audios de uno en uno (mediante `spawn` local o `fetch` con reintentos hacia FastAPI), el cliente consulta periódicamente el estado. Al terminar, el archivo temporal se elimina del disco y el resultado permanece en memoria durante **30 minutos**.

---

## 💻 Ejemplo de Integración en Cliente (JavaScript `fetch`)

A continuación se muestra un ejemplo completo de cómo subir un archivo de audio, encolar la transcripción y realizar el bucle de *polling* contra `/status/:jobId` hasta obtener el resultado:

```javascript
async function transcribeAudio(file, options = {}) {
  const {
    baseUrl = 'http://localhost:3000',
    language = 'es',
    speaker00 = 'Entrevistador',
    speaker01 = 'Invitado',
    pollIntervalMs = 3000
  } = options;

  // 1. Subir el archivo de audio
  const formData = new FormData();
  formData.append('audioFile', file);

  const uploadRes = await fetch(`${baseUrl}/upload-audio`, {
    method: 'POST',
    body: formData
  });
  if (!uploadRes.ok) throw new Error((await uploadRes.json()).error || 'Error al subir el audio');
  const { filename } = await uploadRes.json();

  // 2. Encolar el trabajo de transcripción
  const startRes = await fetch(`${baseUrl}/transcribe`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ filename, language, speaker00, speaker01 })
  });
  if (!startRes.ok) throw new Error((await startRes.json()).error || 'Error al iniciar el trabajo');
  const { jobId } = await startRes.json();

  // 3. Bucle de polling hasta que finalice, falle o se aborte
  while (true) {
    await new Promise((resolve) => setTimeout(resolve, pollIntervalMs));

    const statusRes = await fetch(`${baseUrl}/status/${jobId}`);
    if (!statusRes.ok) throw new Error((await statusRes.json()).error || 'Error al consultar el estado');

    const data = await statusRes.json();

    if (data.status === 'completed') {
      return {
        transcription: data.transcription,
        raw: data.raw
      };
    }

    if (data.status === 'failed') {
      throw new Error(data.error || 'La transcripción ha fallado');
    }

    if (data.status === 'aborted') {
      throw new Error('La transcripción fue cancelada');
    }

    console.log(`Estado: ${data.status} | Posición en cola: ${data.queuePosition}`);
  }
}

// Uso con un elemento <input type="file" id="audioInput" />
document.getElementById('audioInput')?.addEventListener('change', async (e) => {
  const file = e.target.files[0];
  if (!file) return;

  try {
    const result = await transcribeAudio(file, { language: 'es' });
    console.log('Diálogo formateado:\n', result.transcription);
  } catch (err) {
    console.error('Error:', err.message);
  }
});
```

---

## ⚙️ Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto y define las siguientes variables según el modo que utilices:

| Variable | Obligatoria | Por defecto | Descripción |
| :--- | :--- | :--- | :--- |
| `TRANSCRIPTION_MODE` | No | `Local` | Establecer en `FastAPI` para usar el microservicio remoto. Cualquier otro valor ejecutará el script local en Python. |
| `SPARK_WHISPER_URL` | Si es `FastAPI` | - | URL completa del endpoint de transcripción en FastAPI (ej. `http://localhost:8000/transcribe`). |
| `SPARK_API_KEY` | Si es `FastAPI` | - | Clave de autenticación enviada en la cabecera `X-API-Key` hacia FastAPI. |

### Requisitos para el Modo Local
Si `TRANSCRIPTION_MODE` no es `FastAPI`, el controlador requiere:
* Un entorno virtual de Python en `./.venv/bin/python`.
* Un script en `python/transcribe.py` que reciba como argumentos posicionales `<audioPath> <language> <speaker00> <speaker01>` e imprima por `stdout` un JSON válido con un array `segments`.

---

## 🚀 Endpoints de la API

### 1. Subir Archivo de Audio
Sube un archivo de audio al directorio temporal `uploads/` del servidor.

* **Endpoint:** `POST /upload-audio`
* **Content-Type:** `multipart/form-data`
* **Campo del formulario:** `audioFile` (Tamaño máximo: **100 MB**)
* **Formatos permitidos:** `.mp3`, `.wav`, `.m4a`, `.ogg`, `.webm`, `.flac`, `.aac`, `.mp4` (o tipos MIME `audio/*`)

#### Ejemplo de Petición (`cURL`)
```bash
curl -X POST http://localhost:3000/upload-audio \
  -F "audioFile=@/ruta/al/audio.mp3"
```

#### Respuestas
* **200 OK**
```json
{
  "message": "Audio uploaded successfully",
  "filename": "1767204300123-482910482.mp3"
}
```
* **400 Bad Request:** Formato no válido, archivo superior a 100 MB o campo `audioFile` ausente.

---

### 2. Iniciar Trabajo de Transcripción
Encola un archivo previamente subido para iniciar su transcripción en segundo plano.

* **Endpoint:** `POST /transcribe`
* **Content-Type:** `application/json`

#### Cuerpo de la Petición (JSON)

| Parámetro | Tipo | Obligatorio | Por defecto | Descripción |
| :--- | :--- | :--- | :--- | :--- |
| `filename` | `string` | **Sí** | - | El nombre de archivo (`filename`) devuelto por `/upload-audio`. |
| `language` | `string` | No | `"es"` | Código de idioma ISO. Permitidos: `es`, `en`, `de`, `fr`. |
| `speaker00` | `string` | No | `"SPEAKER_00"` | Etiqueta personalizada para el primer hablante (máx. 50 caracteres). |
| `speaker01` | `string` | No | `"SPEAKER_01"` | Etiqueta personalizada para el segundo hablante (máx. 50 caracteres). |

#### Ejemplo de Petición (`cURL`)
```bash
curl -X POST http://localhost:3000/transcribe \
  -H "Content-Type: application/json" \
  -d '{
    "filename": "1767204300123-482910482.mp3",
    "language": "es",
    "speaker00": "Entrevistador",
    "speaker01": "Invitado"
  }'
```

#### Respuestas
* **202 Accepted**
```json
{
  "success": true,
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "queued",
  "queuePosition": 1
}
```
* **400 Bad Request:** Falta el parámetro `filename`.
* **404 Not Found:** El archivo de audio no existe en el servidor.
* **429 Too Many Requests:** La cola está llena (máximo 10 trabajos activos/en espera).

---

### 3. Consultar Estado del Trabajo o Cola
Consulta el progreso de una transcripción específica o el estado general de la cola.

* **Endpoint:** `GET /status/:jobId?` *(también admite `?jobId=...` como parámetro query)*

#### Ejemplo de Petición (Trabajo Específico)
```bash
curl http://localhost:3000/status/550e8400-e29b-41d4-a716-446655440000
```

#### Respuestas
* **200 OK (En cola / Procesando)**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "processing",
  "queuePosition": 0
}
```
* **200 OK (Completado)**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "completed",
  "queuePosition": 0,
  "transcription": "[00:00] Entrevistador : Bienvenido al programa.\n[00:03] Invitado : Muchas gracias por invitarme.\n",
  "raw": {
    "segments": [
      { "start": 0.0, "end": 2.8, "speaker": "SPEAKER_00", "text": "Bienvenido al programa." },
      { "start": 3.1, "end": 5.0, "speaker": "SPEAKER_01", "text": "Muchas gracias por invitarme." }
    ]
  }
}
```
* **200 OK (Fallido)**
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000",
  "status": "failed",
  "queuePosition": 0,
  "error": "The transcription service is temporarily unavailable. Please try again.",
  "retryable": true
}
```
* **200 OK (Estado Global - Sin enviar `jobId`)**
```json
{
  "activeFile": "1767204300123-482910482.mp3",
  "pendingJobs": 2
}
```
* **404 Not Found:** El `jobId` no existe o ha expirado (TTL: 30 minutos tras finalizar).

---

### 4. Abortar Transcripción
Cancela un trabajo en cola o detiene inmediatamente una transcripción en curso.

* **Endpoint:** `POST /abort`
* **Content-Type:** `application/json`

#### Cuerpo de la Petición (JSON)
Envía `jobId` *(recomendado)* o `filename`:
```json
{
  "jobId": "550e8400-e29b-41d4-a716-446655440000"
}
```

#### Respuestas
* **200 OK**
```json
{
  "success": true,
  "message": "Transcription aborted."
}
```
* **404 Not Found:** No se encontró ningún trabajo activo o en cola con ese identificador.
