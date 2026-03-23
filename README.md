# Análisis de Tickets de Soporte y Clasificación Automática con IA (2026)

Análisis end-to-end de 812 tickets de soporte al cliente en español para identificar patrones de prioridad y tipo, comparando los resultados de los operadores humanos con un proceso de clasificación automática usando LangExtract y Mistral 7B.

## 📄 Contenido del repositorio

* `S13\_langextract\_AAC\_v01.ipynb` Pipeline de extracción de entidades (prioridad, tipo, tema, sistema afectado, acción requerida) sobre los emails de soporte usando LangExtract con Mistral 7B vía Ollama.
* `S13\_cleaning\_AAC\_v03.ipynb` Limpieza del resultado: resolución de conflictos cuando el modelo extrae múltiples valores para la misma entidad, y normalización de la prioridad a `high` / `medium` / `low` usando Mistral 7B.
* `dataset-tickets-es-812.csv` Tickets en español.
* `extractions\_clean\_wide.csv` Resultado final limpio.
* `S13\_powerbi\_AAC\_v03.pbix` Power BI con tres páginas: análisis global, comparación de prioridad y tipo, y comparación de tema.
* `S13\_informe\_AAC\_v03.pdf` Informe técnico completo con metodología, resultados y conclusiones.
* `S13\_presentacion\_AAC\_v02.pdf`Presentación del proyecto.

## 🔧 Herramientas

* **Python / pandas** (limpieza, desambiguación, normalización)
* **LangExtract + Mistral 7B** (extracción de entidades con modelo local, resolución de conflictos y clasificación de prioridad)
* **Power BI** (visualización y comparación de resultados)

## 📌 Propósito

Demostrar un pipeline completo de Natural language processing (NLP) aplicado: extracción de entidades, limpieza asistida por LLM, normalización de datos y visualización.

