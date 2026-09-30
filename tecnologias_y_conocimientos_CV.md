# Tecnologías, conocimientos y experiencia técnica

> Documento base para adaptar el perfil profesional, la hoja de vida y las respuestas a sistemas ATS. Las palabras clave están agrupadas por áreas y se derivan de los proyectos desarrollados en los repositorios de **Ssalazarp420**.

## Perfil técnico

Estudiante de Ingeniería con experiencia práctica en **Inteligencia Artificial, Machine Learning, agentes autónomos, sistemas RAG, procesamiento de lenguaje natural, desarrollo backend y frontend, computación en la nube, sistemas embebidos, microcontroladores, electrónica, computación cuántica y análisis de datos**. Capacidad para diseñar prototipos funcionales de extremo a extremo, integrar servicios de IA y nube, construir APIs, automatizar flujos, procesar documentos, trabajar con hardware y documentar arquitecturas, pruebas y despliegues.

## Lenguajes de programación y marcado

- **Python:** desarrollo de APIs, agentes de IA, RAG, procesamiento de documentos, Machine Learning, análisis de datos, automatización, scripts, visualización, integración con hardware y simulación cuántica.
- **C:** programación bare-metal y desarrollo de drivers para microcontroladores STM32.
- **C++ / Arduino:** programación de placas Arduino y ESP32, lectura de sensores, control de motores, PWM, comunicación serial e integración con PlatformIO.
- **JavaScript:** lógica de frontend y aplicaciones web.
- **HTML5:** estructura de interfaces web, formularios, paneles administrativos y páginas de aplicación.
- **CSS3:** diseño visual, responsive design, sistema de tokens, componentes visuales y estilos sin dependencia de CDN.
- **SQL / MySQL:** integración y consulta de bases de datos relacionales.
- **Markdown, JSON, YAML, JSONL:** documentación técnica, configuración de agentes, persistencia estructurada y logging.
- **Bash, PowerShell y entornos Linux/WSL2:** automatización, instalación y operación de proyectos.

## Inteligencia Artificial, Machine Learning y NLP

- **Inteligencia Artificial generativa (Generative AI).**
- **Large Language Models (LLM).**
- **Agentes autónomos y agentes cognitivos.**
- **Multi-agent systems / sistemas multiagente.**
- **Prompt engineering, diseño de prompts y orquestación de agentes.**
- **Retrieval-Augmented Generation (RAG).**
- **Question answering sobre documentación empresarial y clínica.**
- **Búsqueda semántica, recuperación de información y recuperación top-k.**
- **Embeddings y representación vectorial.**
- **Vector databases / bases de datos vectoriales.**
- **Chunking, segmentación de documentos y conservación de metadatos de origen.**
- **Reranking y reordenamiento de resultados por relevancia.**
- **Fallback strategies / estrategias de degradación controlada.**
- **Control de alucinaciones, mundo cerrado (closed-world prompting) y respuestas fundamentadas en fuentes.**
- **Memoria conversacional y gestión de contexto.**
- **Procesamiento de lenguaje natural (NLP).**
- **Reconocimiento de intenciones, negaciones y lenguaje ambiguo.**
- **Clasificación basada en reglas y sistemas de decisión.**
- **Triaje inicial y clasificación de severidad verde/amarillo/rojo.**
- **Speech-to-Text (STT), transcripción de audio y procesamiento de voz.**
- **Text-to-Speech (TTS) y síntesis de voz local.**
- **Conversational AI, chatbots y voice agents.**
- **Evaluación de agentes, gold sets, métricas de recall, latencia y costo por interacción.**
- **Trazabilidad de respuestas y citación de fuentes.**

## Frameworks y librerías de IA

- **LangChain** y **LangChain Community** para orquestación, cadenas, recuperación y conexión con modelos.
- **CrewAI** y **CrewAI Tools** para sistemas multiagente, definición de agentes, tareas y crews.
- **Google Gemini / Google GenAI** para generación de respuestas.
- **OpenAI API** y **Azure OpenAI** para integración con modelos de lenguaje.
- **Cohere API:** generación, embeddings y reranking multilingüe.
- **Groq Whisper:** transcripción de audio.
- **Piper TTS:** síntesis de voz local.
- **Sentence Transformers** y modelos como `paraphrase-multilingual-MiniLM-L12-v2` para embeddings locales.
- **Transformers, Tokenizers, Hugging Face Hub, Safetensors y PyTorch** para modelos de lenguaje y embeddings.
- **ChromaDB:** almacenamiento, persistencia y consulta de vectores.
- **n8n:** automatización y orquestación visual de agentes y flujos.

## Machine Learning y análisis de datos

- **Exploratory Data Analysis (EDA).**
- **Limpieza, transformación y preparación de datos.**
- **Feature engineering y selección de variables.**
- **División de datos en entrenamiento y prueba.**
- **Entrenamiento, evaluación y comparación de modelos.**
- **Clasificación binaria**, incluyendo predicción de victoria del equipo local en datos de la NBA.
- **Manejo de clases desbalanceadas** con `imbalanced-learn`.
- **Serialización y reutilización de modelos** mediante Joblib y archivos Pickle.
- **Validación de resultados, métricas y análisis de desempeño.**
- **Pandas, NumPy, SciPy, Scikit-learn.**
- **Matplotlib y Seaborn** para visualización y análisis exploratorio.
- **Jupyter Notebook y Google Colab** para experimentación reproducible.
- **CSV, XLSX, JSON y datos tabulares.**

## Procesamiento de documentos y datos no estructurados

- Extracción de texto desde **PDF, PDF escaneado, DOCX, XLSX, PPTX, HTML, Markdown y CSV**.
- **OCR (Optical Character Recognition)** con Amazon Textract.
- Extracción por página, hoja y diapositiva.
- Limpieza, normalización y estructuración de contenido.
- Indexación documental y generación de catálogos de conocimiento.
- `pypdf`, `pdfplumber`, `python-docx`, `openpyxl`, `python-pptx`, `BeautifulSoup4`, `markdown` y `pandas`.
- Gestión de corpus documentales, metadatos, fuentes, secciones y trazabilidad.

## Desarrollo backend y APIs

- **FastAPI:** construcción de APIs REST de alto rendimiento.
- **Uvicorn** y **Gunicorn** para servidores ASGI y despliegue.
- **Flask:** desarrollo de aplicaciones web y despliegue de modelos de Machine Learning.
- Diseño de endpoints REST, incluyendo autenticación, sesiones, chat, salud del servicio, métricas y administración.
- **Pydantic** para validación y serialización de datos.
- **CORS**, `StaticFiles`, `FileResponse` y servicio de activos frontend.
- **Multipart/form-data** para carga de archivos.
- Documentación interactiva de APIs con **OpenAPI / Swagger** a través de FastAPI.
- Persistencia de sesiones, turnos, métricas, resúmenes y datos de aplicación.
- Serialización JSON, incluyendo manejo de tipos `Decimal`.
- Health checks, smoke tests, observabilidad y métricas de latencia P50/P95.

## Desarrollo frontend y aplicaciones web

- HTML5, CSS3 y JavaScript.
- Interfaces web para administración, llamadas de voz, chat, formularios y visualización de resultados.
- **Streamlit** para aplicaciones de datos y chat con historial, feedback y fuentes citadas.
- Interfaces de administración y gestión de conocimiento.
- Diseño de sistemas visuales con tokens de color, tipografía, espaciado, bordes, sombras y componentes reutilizables.
- Desarrollo offline-first de interfaces sin CDN ni fuentes remotas para demos.
- Formularios HTML, plantillas, navegación, paneles, tarjetas, badges, métricas, burbujas de chat y listas de documentos.
- **CORS**, integración frontend-backend y consumo de APIs.

## Cloud computing y arquitectura distribuida

### AWS

- **AWS Lambda** y funciones serverless en Python.
- **Amazon S3** para almacenamiento de archivos y hosting de sitios web estáticos.
- **Amazon API Gateway** para exponer APIs.
- **Amazon DynamoDB** como base de datos NoSQL serverless.
- **Amazon SNS** para notificaciones asíncronas por correo.
- **Amazon Textract** para OCR y extracción inteligente de texto.
- **Amazon Translate** para traducción neuronal automática.
- **IAM**, roles de ejecución, políticas administradas y resolución de errores `AccessDenied`.
- Arquitecturas **serverless**, **event-driven**, reactivas y orientadas a eventos.
- Flujos de ingesta, procesamiento, persistencia, notificación y consulta.

### Microsoft Azure

- **Azure Static Web Apps** para frontend.
- **Azure OpenAI Service** para integración con modelos generativos.
- **Azure Cosmos DB** como base de datos NoSQL.
- Gestión de endpoints, deployments, API versions, connection strings y secretos mediante variables de entorno.

### Oracle Cloud Infrastructure (OCI)

- **OCI Generative AI Inference** para embeddings y LLM.
- **Oracle Cloud Infrastructure (OCI)** y despliegue de aplicaciones containerizadas.
- **OCI Container Registry (OCIR)**.
- **OCI Container Instances** y arquitectura ARM64.
- **OCI Vault** para almacenamiento de secretos y API keys.
- **OCI VCN**, IAM, Dynamic Groups y políticas.
- Docker multi-architecture y despliegue en nube.

### Railway y despliegue de aplicaciones

- **Railway** para hosting de bases de datos MySQL y servicios de aplicación.
- Configuración por variables de entorno y separación entre entornos locales y productivos.

## Arquitecturas y patrones de diseño

- Arquitectura **cliente-servidor**.
- Arquitectura **frontend/backend desacoplada**.
- **REST API** y comunicación HTTP.
- Arquitectura **serverless**.
- Arquitectura **event-driven / orientada a eventos**.
- Arquitectura reactiva para procesamiento de archivos.
- **RAG pipeline:** ingestión → extracción → limpieza → chunking → embeddings → indexación → retrieval → reranking → generación → citación.
- Arquitectura de agentes con separación entre herramientas, tareas, memoria, recuperación y generación.
- **Multi-agent orchestration**.
- Patrón de fallback en cascada para proveedores de IA.
- Arquitectura modular por dominios: ingestion, indexing, retrieval, generation, agent, decision, call, admin y utils.
- Persistencia local de índices vectoriales y reconstrucción reproducible de artefactos.
- Arquitectura de procesamiento batch y procesamiento bajo demanda.
- Arquitectura de aplicaciones interactivas y conversacionales.
- Sistemas de control embebido con lectura → procesamiento → actuación.
- Drivers personalizados y abstracción por periféricos.
- Programación bare-metal y acceso directo a registros.
- Máquina de estados y control autónomo para robot anticolisión.

## Bases de datos y persistencia

- **MySQL**: consultas de datos de Recursos Humanos.
- **Azure Cosmos DB**: persistencia NoSQL para usuarios, casos y sesiones.
- **Amazon DynamoDB**: persistencia de segmentos de traducción y resultados.
- **ChromaDB**: índice vectorial local persistente con búsqueda por similitud coseno.
- Persistencia en JSON, JSONL, CSV, Pickle, SQLite y archivos estructurados.
- Diseño de metadatos para trazabilidad documental.
- Gestión de sesiones, historiales, turnos, métricas y feedback.

## Seguridad, autenticación y configuración

- **JWT (JSON Web Tokens)** para autenticación.
- Control de acceso basado en roles (**RBAC**): estudiante, docente, encargado y administrador.
- Hashing de contraseñas con **Passlib** y **bcrypt**.
- Gestión de secretos y credenciales mediante variables de entorno y archivos `.env` no versionados.
- API keys, endpoints, deployment names, connection strings, JWT secrets y ARNs.
- **IAM**, políticas de mínimo privilegio y roles de ejecución.
- **OCI Vault** y configuración segura de secretos.
- CORS y separación de configuración por ambiente.
- Conciencia de seguridad: no exponer API keys, credenciales, contraseñas ni cadenas de conexión.
- Consideraciones de privacidad, datos sintéticos y uso responsable de IA en contextos clínicos.

## Sistemas embebidos, electrónica y hardware

- **Arduino Uno**, **ESP32**, **ESP32 WROOM 3U**, **STM32 Nucleo** y **BluePill**.
- **PlatformIO**, Arduino IDE, Visual Studio Code y STM32CubeIDE.
- Programación de microcontroladores y sistemas embebidos.
- GPIO, entradas y salidas digitales, ADC y conversión analógico-digital.
- Timers, interrupciones externas (**EXTI**) y PWM.
- UART / USART, comunicación serial y monitor serial.
- **I2C** y direccionamiento de múltiples dispositivos en el mismo bus.
- Drivers personalizados a nivel de registro (**bare metal**), sin depender de HAL.
- Diseño, implementación y prueba de librerías propias para periféricos.
- Sensores **VL53L0X**, **OPT101**, **HC-SR04** y lectura de distancia, luz y variables analógicas.
- Control de motores DC, motores paso a paso y minibombas.
- Drivers **L298N** y **ULN2003**.
- Motor paso a paso **28BYJ-48**.
- Puentes H, control de dirección, velocidad y alimentación externa.
- Robot autónomo anticolisión con sensores ultrasónicos y motores de oruga.
- Calibración, promediado de muestras, reducción de ruido y detección de lecturas fuera de rango.
- Conversión de ADC a voltaje y estimación de nivel de tanque.
- Control manual y automático de bombas por altura deseada.
- Protocolos seriales propios y comandos como `SPEED,<valor>`.

## Computación cuántica y aceleración GPU

- **NVIDIA CUDA-Q / CUDA Quantum**.
- Python 3.10, Conda, Miniconda y WSL2 Ubuntu.
- Ejecución en GPU NVIDIA mediante backend `nvidia-fp32`.
- CUDA 12, CuPy y bibliotecas cuánticas NVIDIA.
- Algoritmos cuánticos **Deutsch-Jozsa** y **Bernstein-Vazirani**.
- Oráculos cuánticos, circuitos gate-based y phase kickback.
- Qubits auxiliares, compuertas CNOT y compuertas Z locales.
- Eliminación de qubit auxiliar y reducción de profundidad de circuito.
- Discrete-Time Quantum Walks (DTQW).
- Comparación de número de qubits, profundidad de circuitos y escalabilidad.
- Simulación, análisis de complejidad y benchmarking cuántico.
- Compatibilidad de drivers NVIDIA, instalación `--no-build-isolation` y gestión de entornos Conda.

## Audio, voz y aplicaciones conversacionales

- Diseño de agentes de voz para seguimiento postoperatorio.
- Interfaz de llamada desde navegador.
- Captura, transcripción y respuesta de audio por turnos.
- **Groq Whisper** para Speech-to-Text.
- **Piper TTS** para Text-to-Speech local.
- Gemini para generación de respuestas.
- Control de latencia end-to-end.
- Métricas de P50/P95, tokens de entrada/salida, invocaciones al modelo, consultas RAG y costo estimado.
- Manejo de síntomas, lenguaje regional, negaciones y descripciones ambiguas.
- Escalamiento a humano y clasificación preliminar de riesgo.

## Traducción automática y procesamiento multimedia

- Plataformas CAT (**Computer-Assisted Translation**).
- Traducción automática neuronal inglés-español.
- Procesamiento de archivos TXT y PDF.
- OCR de PDFs mediante Amazon Textract.
- Segmentación de textos y almacenamiento de pares origen-destino.
- Notificaciones asíncronas posteriores al procesamiento.
- Integración de frontend web con resultados traducidos mediante API Gateway.

## DevOps, contenedores y herramientas de desarrollo

- **Git y GitHub** para control de versiones, repositorios y documentación.
- **Docker**, Dockerfiles, imágenes reproducibles y ejecución mediante `docker run`.
- Docker multi-arch y builds ARM64.
- **Docker Compose** y configuración de servicios cuando aplica.
- **GitHub Actions** y automatización de workflows.
- **UV**, pip, Conda, entornos virtuales `venv` y gestión de dependencias.
- Requirements pinneados y control de compatibilidad de versiones.
- `.env.example`, configuración reproducible y separación de secretos.
- Linux, WSL2, Windows, PowerShell y terminal.
- Scripts de instalación, ingesta, indexación, smoke testing y recolección de métricas.
- Despliegue local, serverless y cloud.
- Logs estructurados **JSON Lines (JSONL)**.
- Observabilidad, latencia, métricas operativas y trazabilidad.

## Testing, QA y calidad técnica

- **Pytest** para pruebas automatizadas.
- Smoke tests y pruebas de flujo completo.
- Casos de prueba funcionales para agentes y APIs.
- Gold sets para evaluación de retrieval y decisiones clínicas.
- Validación de respuestas, fuentes recuperadas y métricas.
- Pruebas de health check.
- Evaluación de modelos y comparación de enfoques.
- Detección y resolución de errores de dependencias y compatibilidad.
- Manejo de errores `AccessDenied`, conflictos de CUDA, incompatibilidad de wheels, errores de serialización y fallos de carga de modelos.
- Documentación de decisiones técnicas, limitaciones y deuda técnica.

## Automatización y flujos de trabajo

- Automatización de agentes y tareas con **n8n**.
- Automatización multiagente con **CrewAI**.
- Ingesta automática de documentos.
- Construcción de catálogos de conocimiento e índices vectoriales.
- Procesamiento por eventos con AWS Lambda.
- Scripts de carga de assets y documentos.
- Generación automática de reportes.
- Notificaciones por correo usando Amazon SNS.
- Persistencia y consulta de métricas operativas.

## Proyectos representativos

- **Psi-IA — Entrenamiento de Psicólogos:** plataforma clínica educativa con FastAPI, Azure OpenAI, LangChain, Azure Cosmos DB, JWT, RBAC, simulación de pacientes, sesiones terapéuticas, análisis automático y paneles por rol.
- **TechSphere Voice Agent:** agente de voz postoperatorio con FastAPI, Gemini, Groq Whisper, Piper TTS, ChromaDB, Sentence Transformers, RAG, triaje, métricas, trazabilidad, frontend administrativo y despliegue preparado para demos locales.
- **Andina IA:** agente corporativo RAG con LangChain, extracción multimodal de documentos, Cohere Embed v4, Chroma, reranking, Gemini 2.5 Flash-Lite, Streamlit, Docker y Oracle Cloud Infrastructure.
- **HR Buddy:** asistente virtual de Recursos Humanos con n8n, Cohere Chat Model, Cohere Embeddings, Simple Memory, Simple Vector Store, MySQL, Railway y Telegram Bot.
- **Plataforma de traducción asistida AWS:** arquitectura serverless event-driven con S3, Lambda, Textract, Translate, DynamoDB, SNS, API Gateway e IAM.
- **Bootcamp IA NBA:** análisis de datos y Machine Learning para predecir la victoria del equipo local, con Pandas, NumPy, Scikit-learn, Imbalanced-learn, Joblib, Flask, Jupyter, Matplotlib y Seaborn.
- **Hackaton DeepPunkIA / Techpartner Crew:** sistema multiagente con CrewAI, LangChain, OpenAI, herramientas de agentes, configuración YAML, tareas colaborativas y generación automatizada de reportes.
- **Simulación CUDA-Q:** implementación y benchmarking de Deutsch-Jozsa y Bernstein-Vazirani con NVIDIA CUDA-Q, GPU NVIDIA, phase kickback, oráculos, DTQW y análisis de circuitos.
- **Sistemas embebidos STM32:** desarrollo bare-metal de drivers GPIO, ADC, I2C, USART, Timers, PWM y EXTI, integrados en un robot autónomo anticolisión.
- **PlatformIO / Microcontroladores:** Arduino, ESP32, sensores VL53L0X y OPT101, bombas, motores, PWM, I2C, UART, interfaces Tkinter y visualización serial con Matplotlib.
- **HTML_Backend:** desarrollo de interfaces web con HTML5 y CSS3, páginas estructuradas, estilos, navegación y componentes visuales.

## Competencias técnicas transferibles

- Diseño de soluciones de IA de extremo a extremo.
- Integración de múltiples proveedores de modelos y servicios cloud.
- Diseño de pipelines de datos y conocimiento.
- Desarrollo de prototipos funcionales orientados a producto.
- Diseño de APIs y contratos de integración.
- Modularización de código y separación por dominios.
- Persistencia relacional, NoSQL y vectorial.
- Procesamiento de datos estructurados y no estructurados.
- Diseño de sistemas tolerantes a fallos mediante fallback.
- Optimización de costos, tokens, latencia y consumo de memoria.
- Depuración de errores de infraestructura, dependencias y despliegue.
- Documentación de arquitectura, decisiones técnicas, instalación y operación.
- Trabajo con datos sintéticos, evaluación reproducible y uso responsable de IA.
- Integración hardware-software y validación experimental.
- Comunicación técnica, análisis de problemas y aprendizaje autónomo.

## Palabras clave ATS

`Python`, `C`, `C++`, `JavaScript`, `HTML5`, `CSS3`, `SQL`, `FastAPI`, `Flask`, `Uvicorn`, `Gunicorn`, `Pydantic`, `REST API`, `API Gateway`, `LangChain`, `CrewAI`, `n8n`, `OpenAI`, `Azure OpenAI`, `Google Gemini`, `Cohere`, `Groq`, `Whisper`, `Piper TTS`, `LLM`, `Generative AI`, `Artificial Intelligence`, `Machine Learning`, `Deep Learning`, `NLP`, `RAG`, `Retrieval-Augmented Generation`, `AI Agents`, `Autonomous Agents`, `Multi-Agent Systems`, `Prompt Engineering`, `Embeddings`, `Vector Database`, `ChromaDB`, `Sentence Transformers`, `Hugging Face`, `PyTorch`, `Transformers`, `Reranking`, `Semantic Search`, `Information Retrieval`, `Question Answering`, `Speech-to-Text`, `Text-to-Speech`, `Chatbot`, `Voice Agent`, `Pandas`, `NumPy`, `SciPy`, `Scikit-learn`, `Imbalanced-learn`, `Joblib`, `Matplotlib`, `Seaborn`, `Jupyter`, `Google Colab`, `OCR`, `Amazon Textract`, `Amazon Translate`, `AWS Lambda`, `Amazon S3`, `Amazon DynamoDB`, `Amazon SNS`, `AWS IAM`, `Serverless`, `Event-Driven Architecture`, `Azure Static Web Apps`, `Azure Cosmos DB`, `Oracle Cloud Infrastructure`, `OCI`, `OCIR`, `OCI Vault`, `OCI VCN`, `Container Instances`, `Railway`, `MySQL`, `Docker`, `Docker ARM64`, `Docker Multi-Architecture`, `Git`, `GitHub`, `GitHub Actions`, `Linux`, `WSL2`, `Conda`, `pip`, `uv`, `pytest`, `JSONL`, `JWT`, `RBAC`, `Passlib`, `bcrypt`, `Arduino`, `ESP32`, `STM32`, `STM32CubeIDE`, `PlatformIO`, `Bare Metal`, `Embedded Systems`, `GPIO`, `ADC`, `I2C`, `UART`, `USART`, `PWM`, `Timers`, `EXTI`, `VL53L0X`, `OPT101`, `HC-SR04`, `L298N`, `ULN2003`, `Robotics`, `CUDA-Q`, `CUDA Quantum`, `CUDA`, `GPU Computing`, `Quantum Computing`, `Deutsch-Jozsa`, `Bernstein-Vazirani`, `Quantum Walks`, `Quantum Algorithms`, `Cloud Computing`, `Data Engineering`, `Document Processing`, `Technical Documentation`, `Observability`, `Testing`, `QA`, `Agile`, `System Design`, `Software Architecture`.

## Nota de uso para la hoja de vida

Este documento es una base técnica amplia. Para cada vacante conviene seleccionar únicamente las tecnologías y responsabilidades que estén relacionadas con el cargo, mantener las palabras clave del anuncio y convertir los proyectos más relevantes en logros medibles. No se deben presentar como experiencia profesional remunerada las tecnologías que solo correspondan a ejercicios académicos, prototipos o proyectos personales.
