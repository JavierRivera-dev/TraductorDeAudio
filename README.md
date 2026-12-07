# TraductorDeAudio

Aplicación web para grabar audio desde el navegador, transcribirlo con OpenAI Whisper y traducir el texto reconocido con DeepL.

El proyecto incluye una interfaz responsive construida con HTML, CSS y JavaScript. Permite iniciar y detener una grabación, convertirla a WAV en el navegador, enviarla al servidor Flask, detectar el idioma, mostrar la transcripción y elegir el idioma de destino de la traducción.

## Vista previa

### Estado inicial

![Pantalla principal del Traductor de audio](capturas/main.png)

### Grabación transcrita

![Resultado de la grabación y transcripción](capturas/resultado.png)

### Traducción completada

![Texto traducido al idioma seleccionado](capturas/traduccion.png)

## Funcionalidades

- Grabación de audio desde el micrófono del navegador.
- Conversión automática de la grabación a formato WAV de 16 bits.
- Detección del idioma y transcripción mediante el modelo `small` de Whisper.
- Traducción del texto mediante la API de DeepL.
- Traducción disponible a español, inglés, francés, alemán, italiano, portugués, chino y japonés.
- Estados visuales de grabación, conversión, transcripción y traducción.
- Mensajes de error para permisos, formatos no admitidos, archivos vacíos y fallos del servidor.
- Guardado temporal de cada grabación como `pagina/audio_temp.wav`.

## Tecnologías

- **Python 3**
- **Flask** para la aplicación web y la API
- **OpenAI Whisper** para transcripción y detección de idioma
- **DeepL API** para traducción
- **python-dotenv** para cargar la clave desde `.env`
- **HTML, CSS y JavaScript** para la interfaz
- **MediaRecorder API** y **Web Audio API** para grabar y convertir el audio
- **FFmpeg** como dependencia del sistema requerida por Whisper

## Flujo de funcionamiento

1. El usuario inicia la grabación desde el navegador.
2. JavaScript obtiene acceso al micrófono y guarda los fragmentos emitidos por `MediaRecorder`.
3. Al detenerla, el navegador decodifica el audio y lo convierte a un archivo WAV.
4. El archivo se envía a `POST /api/grabar_audio`.
5. Flask guarda el archivo como `pagina/audio_temp.wav`.
6. JavaScript solicita `POST /api/transcribir_audio`.
7. Flask ejecuta Whisper con el modelo `small` y devuelve el texto y el idioma detectado.
8. El usuario selecciona un idioma y pulsa **Traducir**.
9. JavaScript envía el texto a `POST /api/traducir_texto`.
10. Flask usa DeepL y devuelve el texto traducido.

Cada grabación sustituye al archivo temporal anterior.

## API interna

| Método | Ruta | Función |
|---|---|---|
| `GET` | `/` | Muestra la página principal |
| `POST` | `/api/grabar_audio` | Recibe y guarda la grabación WAV |
| `POST` | `/api/transcribir_audio` | Transcribe `pagina/audio_temp.wav` |
| `POST` | `/api/traducir_texto` | Traduce el texto al idioma solicitado |

### `/api/grabar_audio`

Recibe un archivo con el nombre de campo `audio` y el tipo MIME `audio/wav`.

Respuestas principales:

- `200`: grabación guardada correctamente.
- `400`: no se recibió audio o el archivo está vacío.
- `415`: el formato no es compatible.
- `500`: no se pudo guardar el archivo.

### `/api/transcribir_audio`

Lee `pagina/audio_temp.wav`, carga el modelo Whisper `small` y devuelve:

```json
{
  "texto_transcrito": "Texto reconocido",
  "idioma_detectado": "es"
}
```

Si no existe el archivo o falla la transcripción, devuelve el estado HTTP correspondiente y un mensaje de error.

### `/api/traducir_texto`

Recibe los campos de formulario:

- `texto`: texto obtenido de la transcripción.
- `idioma_destino`: código de idioma reconocido por DeepL.

Ejemplo de respuesta:

```json
{
  "texto_traducido": "Texto traducido"
}
```

## Requisitos

- Windows 10/11 u otro sistema compatible con Python y FFmpeg.
- Python 3.10 o superior recomendado.
- Navegador moderno compatible con `MediaRecorder`, `getUserMedia` y `Web Audio API`.
- Micrófono disponible.
- Acceso a internet:
  - Para descargar el modelo Whisper la primera vez.
  - Para realizar las solicitudes a DeepL.
- Una clave válida de DeepL.
- FFmpeg instalado y disponible en `PATH`.

## Instalación

### 1. Crear el entorno virtual

Desde la raíz del proyecto, abre PowerShell y ejecuta:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Si PowerShell bloquea la activación del entorno virtual:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 2. Instalar FFmpeg

Con Chocolatey:

```powershell
choco install ffmpeg
```

Con Scoop:

```powershell
scoop install ffmpeg
```

También puedes descargar una compilación oficial desde [ffmpeg.org](https://ffmpeg.org/download.html). Después de instalarlo, abre una terminal nueva y verifica:

```powershell
ffmpeg -version
```

### 3. Configurar DeepL

1. Crea una cuenta y genera una clave API en [DeepL](https://www.deepl.com/es/pro-api).
2. Copia el archivo de ejemplo:

```powershell
Copy-Item .env.example .env
```

3. Edita `.env` y sustituye el valor de ejemplo:

```text
API_KEY=tu_clave_de_deepl
```

No subas tu clave real al repositorio ni la compartas en código o capturas.

## Ejecutar la aplicación

Con el entorno virtual activado, ejecuta desde la raíz del proyecto:

```powershell
python .\pagina\app.py
```

Abre [http://127.0.0.1:5000](http://127.0.0.1:5000) en el navegador.

La primera transcripción puede tardar más tiempo porque Whisper debe descargar el modelo `small`. Después de la descarga, el modelo se reutiliza desde el caché local.

## Uso

1. Permite el acceso al micrófono cuando el navegador lo solicite.
2. Pulsa **Grabar audio**.
3. Habla claramente frente al micrófono.
4. Pulsa **Detener grabación**.
5. Espera a que el archivo se convierta, guarde y transcriba.
6. Revisa el texto reconocido y el idioma detectado.
7. Selecciona un idioma de destino y pulsa **Traducir**.

La grabación requiere un contexto seguro. `localhost` normalmente funciona en desarrollo; en redes o servidores remotos puede ser necesario usar HTTPS.

## Estructura del proyecto

```text
TraductorDeAudio/
|-- capturas/
|   |-- main.png               Pantalla principal
|   |-- resultado.png          Resultado con transcripcion
|   `-- traduccion.png         Traduccion completada
|-- pagina/
|   |-- app.py                 Aplicación Flask y endpoints
|   |-- audio_temp.wav         Última grabación temporal
|   |-- static/
|   |   |-- script.js          Grabacion y llamadas a la API
|   |   `-- style.css          Estilos de la interfaz
|   `-- templates/
|       `-- index.html         Interfaz principal
|-- .env                       Configuracion local con la clave API
|-- .env.example               Ejemplo de variables de entorno
|-- .gitignore
|-- README.md
`-- requirements.txt           Dependencias de Python
```

## Códigos de idioma disponibles

| Idioma | Código |
|---|---|
| Español | `es` |
| Inglés | `en` |
| Francés | `fr` |
| Alemán | `de` |
| Italiano | `it` |
| Portugués | `pt` |
| Chino | `zh` |
| Japonés | `ja` |

## Solución de problemas

### El navegador no permite grabar

- Usa `http://127.0.0.1:5000` o una conexión HTTPS.
- Comprueba que el sitio tenga permiso para usar el micrófono.
- Revisa que el navegador y el dispositivo tengan seleccionada la entrada correcta.
- Cierra otras aplicaciones que estén usando el micrófono.

### FFmpeg no se encuentra

Verifica la instalación y reinicia la terminal:

```powershell
ffmpeg -version
```

Si el comando no funciona, agrega FFmpeg a `PATH` o reinstálalo con Chocolatey/Scoop.

### DeepL devuelve un error

- Confirma que `.env` existe en la raíz del proyecto.
- Comprueba que `API_KEY` contiene una clave válida.
- Reinicia Flask después de cambiar `.env`.
- Verifica que la cuenta mantenga cuota disponible.

### Whisper tarda mucho o consume mucha memoria

El modelo usado por la aplicación es `small`. La primera ejecución necesita descargarlo y requiere más recursos que las siguientes. Whisper puede funcionar con CPU, aunque una ejecución con GPU compatible puede ser más rápida.

## Entorno virtual

Activar el entorno desde la raíz del proyecto:

```powershell
.\.venv\Scripts\Activate.ps1
```

Desactivar el entorno:

```powershell
deactivate
```
