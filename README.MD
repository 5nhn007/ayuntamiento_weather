**English downstairs 
# 🌤️ Sistema de Monitoreo Meteorológico - Ayuntamiento

Una aplicación de consola robusta desarrollada en Python para el Ayuntamiento de Madrid. Este sistema centraliza los datos climáticos de diferentes distritos, valida las entradas de información al instante para prevenir errores humanos, gestiona excepciones de forma segura sin colgarse y activa automáticamente protocolos de emergencia ante eventos climáticos extremos.

---

## 🚀 Características principales

- **Menú Principal Fluido:** Navegación ininterrumpida entre la consulta de datos, el registro de métricas y la salida del programa.
- **Calibración y Validación de Datos:** Bloquea datos irreales (ej. temperaturas mayores a 60ºC o humedad por encima del 100%) y evita estrictamente el registro de duplicados para una misma zona en la misma fecha.
- **Control de Errores Robusto:** Implementa bloques `try-except` para gestionar de forma segura las entradas inválidas del usuario (como escribir letras en campos numéricos).
- **Sistema de Alertas de Emergencia:** Banners automáticos de alerta roja para calor extremo (≥ 40ºC), temperaturas de congelación (≤ 0ºC) y riesgo de inundaciones/lluvias fuertes (≥ 95% de humedad).
- **Persistencia en JSON:** Simula una base de datos activa leyendo y escribiendo directamente en un archivo local `data.json` (mock).
- **Cálculos Estadísticos Básicos:** Filtra la información por distrito geográfico y calcula al instante la media de temperatura y humedad.

---

## 🛠️ Estructura del Proyecto

- `app.py`: El núcleo de la aplicación que contiene el bucle principal, la lógica de validación y las funciones del sistema.
- `data.json`: La base de datos simulada que almacena el historial de registros meteorológicos.
- `.gitignore`: Archivo que asegura que los archivos locales del sistema y las dependencias del entorno virtual no se suban al repositorio.

---

## 🔧 Instalación y Configuración

Sigue estos pasos para configurar y ejecutar la aplicación de forma local en tu máquina:

1. **Descarga o clona los archivos del proyecto** en tu directorio local.
2. **Abre tu terminal** dentro de la carpeta del proyecto:
   ```bash
   cd ayuntamiento_weather




# 🌤️ Ayuntamiento Weather Monitoring System

A robust command-line application built in Python for the Madrid Ayuntamiento. This system centralizes climate data from various districts, validates data inputs to prevent human error, handles exceptions gracefully without crashing, and automatically triggers safety protocols during extreme weather events.

---

## 🚀 Features

- **Fluent Main Menu:** Seamless navigation between consulting data, registering data, and exiting.
- **Data Calibration & Validation:** Blocks unrealistic data (e.g., temperatures above 60ºC or humidity over 100%) and strictly prevents duplicate entries for the same zone on the same date.
- **Robust Error Handling:** Uses `try-except` blocks to manage invalid user inputs (like text in numeric fields) safely.
- **Emergency Alert System:** Automatic red alert banners for extreme heat (≥ 40ºC), freezing temperatures (≤ 0ºC), and flood risks (≥ 95% humidity).
- **JSON Persistence:** Simulates a live database by reading from and writing directly to a local `data.json` mock file.
- **Statistical Estimates:** Filters data by geographical district and instantly calculates the average temperature and humidity.

---

## 🛠️ Project Structure

- `app.py`: The core application containing the program loop, validation logic, and features.
- `data.json`: The mock database storing weather history records.
- `.gitignore`: Ensures local system files and virtual environment dependencies are not tracked.

---

## 🔧 Installation & Setup

Follow these steps to set up and run the application locally on your machine:

1. **Clone or download the project files** to your local directory.
2. **Open your terminal** inside the project folder:
   ```bash
   cd ayuntamiento_weather