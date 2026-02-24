# 🧠 DocMind — RAG Agent 100% Local

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688?logo=fastapi&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-LLM%20Local-FF6B35?logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-Vector%20DB-E8522D?logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-Embeddings-FFD21E?logo=huggingface&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?logoColor=white)
![Status](https://img.shields.io/badge/Status-Production%20Ready-brightgreen)
![Offline](https://img.shields.io/badge/Mode-100%25%20Offline-blueviolet?logo=shield&logoColor=white)

> 🔒 **Agente conversacional sobre documentos PDF completamente offline.** Sube cualquier PDF y hazle preguntas en lenguaje natural. Sin APIs externas, sin envío de datos a la nube — todo procesado localmente con Ollama y modelos open-source.

---

## 🎯 ¿Por qué DocMind?

En entornos corporativos y proyectos con datos sensibles, **enviar documentos a APIs externas como ChatGPT es un riesgo de seguridad real**. DocMind resuelve este problema implementando un pipeline RAG completo que corre 100% en tu máquina:

| Característica | DocMind | ChatGPT / APIs externas |
|---------------|---------|------------------------|
| 🔒 Privacidad de datos | ✅ Total — sin salida de datos | ❌ Datos enviados a servidores externos |
| 🌐 Conectividad | ✅ Funciona sin internet | ❌ Requiere conexión |
| 💰 Costo operativo | ✅ Gratuito tras instalación | ❌ Pago por tokens |
| 📄 Documentos sensibles | ✅ Seguros localmente | ⚠️ Riesgo de exposición |
| 🤖 Control del modelo | ✅ Seleccionable y configurable | ❌ Determinado por el proveedor |

---

## 🏗️ Arquitectura del Sistema

<img width="705" height="587" alt="image" src="https://github.com/user-attachments/assets/570011d0-9737-463f-9283-36bcaf4e5268" />

---

## ⚙️ Stack Tecnológico

| Capa | Tecnología | Rol |
|------|------------|-----|
| 🌐 **API Backend** | FastAPI 0.115 | REST API + servidor de frontend |
| 🤖 **LLM Local** | Ollama (llama3.2 / mistral) | Generación de respuestas |
| 🧬 **Embeddings** | sentence-transformers `all-MiniLM-L6-v2` | Vectorización semántica |
| 🗄️ **Vector DB** | ChromaDB (persistente) | Almacenamiento y búsqueda vectorial |
| 📄 **Extracción PDF** | PyMuPDF (fitz) | Parsing de documentos |
| 🐍 **Runtime** | Python 3.8+ / Conda | Entorno de ejecución |
| ⚡ **Servidor ASGI** | Uvicorn | Servidor de alto rendimiento |

---

## 🔄 Pipeline RAG — Cómo funciona

<img width="870" height="636" alt="image" src="https://github.com/user-attachments/assets/b4fb106d-2eb6-435e-a6ab-b7edc1da57da" />

---

## 📡 API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET` | `/` | Sirve el frontend web |
| `GET` | `/health` | Estado de Ollama + KB + modelos disponibles |
| `POST` | `/upload` | Sube y procesa un PDF → retorna chunks indexados |
| `POST` | `/chat` | Consulta al agente RAG → retorna respuesta + fuentes |
| `GET` | `/documents` | Lista documentos en la base de conocimiento |
| `GET` | `/pdf/{name}` | Sirve el PDF para visualización en browser |

---

## 🚀 Instalación y Uso

### 1️⃣ Instalar Ollama y descargar el modelo LLM

```bash
# Descargar Ollama desde https://ollama.com/download
ollama pull llama3.2      # ~2 GB — rápido y eficiente
```
<img width="857" height="190" alt="image" src="https://github.com/user-attachments/assets/ebf33fa8-fc6e-44b0-9747-b233fc1250bb" />

### 2️⃣ Clonar el repositorio y configurar el entorno

```bash
git clone https://github.com/davallejo/docmind-rag-agent.git
cd docmind-rag-agent

conda create -n rag_agent python=3.10
conda activate rag_agent
pip install -r requirements.txt
```
<img width="1099" height="117" alt="image" src="https://github.com/user-attachments/assets/415d1e7c-9807-453d-87c2-2f34c51f64a4" />

### 3️⃣ Configurar variables de entorno

```bash
cp .env.example .env
# Edita .env si deseas cambiar el modelo o la URL de Ollama
```

```env
OLLAMA_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2
```

### 4️⃣ Iniciar el servidor

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```
<img width="1093" height="213" alt="image" src="https://github.com/user-attachments/assets/f2b4beae-afbe-4b35-a0e9-1fcb912ca407" />


### 5️⃣ Abrir en el navegador

```
http://localhost:8000
```
<img width="945" height="508" alt="image" src="https://github.com/user-attachments/assets/35535021-bfd3-4046-87a8-6c5d1c867d1e" />

### ✅ Prueba de Funcionamiento en tiempo real

<img width="1213" height="711" alt="image" src="https://github.com/user-attachments/assets/7449a1dd-3348-4940-9922-ed5bc3b276d9" />

---

## 🤖 Modelos LLM Compatibles

| Modelo | Tamaño | Ideal para |
|--------|--------|-----------|
| `llama3.2` | ~2 GB | ⚡ Velocidad y eficiencia general |
| `mistral` | ~4 GB | 🇪🇸 Excelente rendimiento en español |
| `llama3.1:8b` | ~5 GB | 🧠 Mayor razonamiento y precisión |

Cambia el modelo editando `.env` y ejecutando `ollama pull <modelo>`.

<img width="568" height="56" alt="image" src="https://github.com/user-attachments/assets/7b5273f6-f326-48d5-bea2-baad3bf77d5a" />

---

## 📁 Estructura del Proyecto

```
docmind-rag-agent/
│
├── 🐍 app.py            # API REST con FastAPI (6 endpoints)
├── 🧠 rag.py            # Pipeline RAG: extracción, chunking, embeddings, LLM
├── 📋 requirements.txt  # Dependencias del proyecto
├── 🔧 .env.example      # Plantilla de configuración
│
├── 📂 static/
│   └── 🌐 index.html    # Frontend web (chat UI)
│
├── 📂 uploads/          # PDFs subidos por el usuario
└── 📂 chroma_db/        # Vector DB persistente (ChromaDB)
```
<img width="517" height="200" alt="image" src="https://github.com/user-attachments/assets/a457e949-9c5c-4afc-a996-3004f5ddb4fd" />

---

## 🩺 Indicadores de Estado del Sistema

La interfaz muestra en tiempo real el estado del sistema a través del endpoint `/health`:

| Indicador | Significado |
|-----------|-------------|
| 🟢 **Sistema listo** | Ollama corriendo + modelo disponible + embeddings activos |
| 🟡 **Modelo no disponible** | Ollama activo pero falta ejecutar `ollama pull <modelo>` |
| 🔴 **Ollama offline** | Iniciar Ollama desde el menú de inicio del sistema |
| 🔵 **Embeddings activos** | Modelo local `all-MiniLM-L6-v2` siempre disponible |

<img width="648" height="93" alt="image" src="https://github.com/user-attachments/assets/c82cf52b-50c9-4668-a55f-5ad6f61ce30c" />

---

## 💡 Habilidades Demostradas

✅ Diseño e implementación completa de un pipeline **RAG (Retrieval-Augmented Generation)**  
✅ Integración de **LLMs locales** con Ollama (llama3.2, mistral)  
✅ **Búsqueda semántica vectorial** con ChromaDB y similaridad coseno  
✅ Generación de **embeddings** con sentence-transformers (HuggingFace)  
✅ Extracción y procesamiento de **documentos PDF** con PyMuPDF  
✅ Desarrollo de **REST API** con FastAPI (endpoints, validación, manejo de errores)  
✅ Estrategia de **chunking con solapamiento** para preservar contexto  
✅ Arquitectura orientada a **privacidad y seguridad** de datos (100% offline)  
✅ Configuración de entornos con **Conda** y variables de entorno con `python-dotenv`  

---

## 🗺️ Roadmap

- [x] ✅ Pipeline RAG completo (indexación + recuperación + generación)
- [x] ✅ API REST con FastAPI y 6 endpoints funcionales
- [x] ✅ Soporte multi-modelo (llama3.2, mistral, llama3.1)
- [x] ✅ Vector DB persistente con ChromaDB
- [x] ✅ Frontend web integrado con indicadores de estado en tiempo real
- [ ] 🔍 Soporte para múltiples formatos: `.docx`, `.txt`, `.md`
- [ ] 🧵 Memoria conversacional multi-turno (historial de chat)
- [ ] 📊 Dashboard de analytics: documentos más consultados, latencia, relevancia
- [ ] 🐳 Containerización completa con **Docker Compose** (app + Ollama)
- [ ] 🔐 Autenticación de usuarios y sesiones independientes
- [ ] ☁️ Despliegue en **servidor Linux** con Nginx como reverse proxy

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Consulta el archivo [LICENSE](LICENSE) para más detalles.

---

## 👤 Autor

**Diego Vallejo**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Diego%20Vallejo-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ing-diego-vallejo)
[![GitHub](https://img.shields.io/badge/GitHub-davallejo-181717?logo=github&logoColor=white)](https://github.com/davallejo)
[![Portfolio](https://img.shields.io/badge/Portfolio-davallejo.github.io-4A90D9?logo=githubpages&logoColor=white)](https://davallejo.github.io/)
