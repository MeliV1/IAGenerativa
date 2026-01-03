# 📰 Asistente de Clasificación y Resumen de Noticias con GenAI

![Python](https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-Ready-orange?style=for-the-badge&logo=googlecolab&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Hugging_Face-Transformers-yellow?style=for-the-badge&logo=huggingface&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-Powered-green?style=for-the-badge&logo=chainlink&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)

> **Una solución ligera basada en Small Language Models (SLMs) para combatir la sobrecarga informativa.**

---

## 📺 Demo y Explicación del Proyecto

¡Mira el video completo de la presentación y funcionamiento del proyecto! Haz clic en la imagen de abajo:

[![Ver Video Explicativo en YouTube](https://img.youtube.com/vi/_zVWa67ZC7s/0.jpg)](https://youtu.be/_zVWa67ZC7s?si=wawZDzN_1mXo5pEQ)

---

## 📖 Descripción

En la actualidad, el volumen de noticias en internet es abrumador. Este proyecto propone un **asistente inteligente** capaz de procesar artículos de noticias para entregar dos resultados clave de forma inmediata:
1.  **Clasificación Temática:** Determina si la noticia es de *Mundo, Deportes, Negocios o Tecnología*.
2.  **Resumen Conciso:** Genera una síntesis abstractiva de los puntos más importantes.

El sistema está diseñado para ejecutarse en entornos limitados como **Google Colab**, utilizando modelos pre-entrenados y orquestados mediante **LangChain**.

## ✨ Características Principales

* **Clasificación Automática:** Implementación de `bert-base-uncased-ag_news` para categorización precisa.
* **Resumen Abstractivo:** Uso de `google/flan-t5-xl` para generar resúmenes coherentes.
* **Interfaz Web Integrada:** Frontend HTML/CSS servido con FastAPI directamente desde el notebook.
* **Acceso Público:** Túnel seguro mediante `ngrok` para probar la API desde cualquier navegador.

## 🛠️ Stack Tecnológico

| Componente | Tecnología | Uso |
| :--- | :--- | :--- |
| **Modelos** | Hugging Face Transformers | BERT (Clasificación) & Flan-T5 (Resumen) |
| **Orquestación** | LangChain | Gestión de Prompts y Cadenas (Chains) |
| **Backend** | FastAPI & Uvicorn | Servidor de inferencia |
| **Infraestructura** | Google Colab | Entorno de ejecución (Requiere GPU T4) |

## 🚀 Instalación y Uso

Este proyecto está optimizado para correr en la nube sin instalaciones locales complejas.

1.  **Abrir en Colab:** Sube el notebook (`.ipynb`) a tu Google Drive.
2.  **Activar GPU:** Ve a `Entorno de ejecución` > `Cambiar tipo de entorno de ejecución` > Selecciona **T4 GPU**.
3.  **Ejecutar celdas:** Corre todas las celdas para instalar dependencias e iniciar el servidor.
4.  **Acceder:** Al final de la ejecución, `ngrok` generará una URL pública (ej. `https://xxxx.ngrok-free.app`). ¡Abre ese enlace para usar el asistente!

## 📊 Resultados y Evaluación

El desarrollo de este proyecto arrojó conclusiones importantes sobre el uso de **Small Language Models (SLMs)**:

* ✅ **Eficiencia en Clasificación:** El modelo BERT demostró ser extremadamente rápido y capaz de correr en CPU sin problemas.
* ⚠️ **Exigencia en Resumen:** El modelo generativo (Flan-T5) requiere obligatoriamente aceleración por **GPU** para mantener tiempos de respuesta aceptables y evitar desbordamiento de memoria RAM.
* 📉 **Limitaciones de Contexto:** La calidad del resumen es óptima en textos de longitud media. En artículos muy extensos, se observó una degradación en la retención de detalles específicos, una limitación inherente al tamaño de los modelos "livianos" seleccionados.

## 📄 Licencia

Este proyecto es de uso educativo y académico. Basado en modelos de código abierto disponibles en Hugging Face Hub.

---
*Desarrollado con ❤️ e IA.*
