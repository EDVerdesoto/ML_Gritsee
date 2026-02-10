# Proyecto de Análisis de Calidad de Pizzas con IA

Este proyecto utiliza modelos de Machine Learning para analizar la calidad de las pizzas a partir de imágenes. Proporciona una interfaz web para subir imágenes, ver los resultados del análisis y gestionar los datos.

## Estructura del Proyecto

El proyecto está dividido en dos componentes principales:

-   `Backend`: Una API de FastAPI que se encarga del procesamiento de imágenes, la ejecución de los modelos de IA y la gestión de la base de datos.
-   `frontend`: Una aplicación de una sola página (SPA) desarrollada con Vue.js que proporciona la interfaz de usuario.

## Requisitos Previos

-   Python 3.8 o superior
-   Node.js 16 o superior
-   pip (manejador de paquetes de Python)
-   npm (manejador de paquetes de Node.js)

## Instrucciones de Uso

### Backend

1.  **Navega al directorio del backend:**
    ```bash
    cd Backend
    ```

2.  **Crea un entorno virtual (recomendado):**
    ```bash
    python -m venv venv
    `venv\Scripts\activate`
    ```

3.  **Instala las dependencias de Python:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Inicia el servidor de FastAPI:**
    ```bash
    uvicorn app.main:app --reload
    ```
    La API estará disponible en `http://127.0.0.1:8000`.

### Frontend

1.  **Navega al directorio del frontend:**
    ```bash
    cd frontend
    ```

2.  **Instala las dependencias de Node.js:**
    ```bash
    npm install
    ```

3.  **Inicia el servidor de desarrollo de Vite:**
    ```bash
    npm run dev
    ```
    La aplicación web estará disponible en `http://localhost:5173` (o el puerto que indique Vite en la terminal).

## Scripts de Procesamiento de Datos

La carpeta `procesamiento` contiene scripts de Python para descargar, limpiar, aumentar y preparar los datos para el entrenamiento de los modelos.

### Descarga y Limpieza (`procesamiento/Descarga y limpieza`)

-   `descarga_archivos.py`: Descarga imágenes de pizzas a partir de un archivo CSV que contiene las URLs y las clasificaciones. Organiza las imágenes en carpetas según las 5 características de calidad.
-   `limpiar_duplicados.py`: Identifica y elimina imágenes duplicadas dentro de la misma subcategoría basándose en su contenido (hash SHA256), conservando solo la imagen con el índice correcto según el CSV.
-   `verificar_con_csv.py`: Comprueba la integridad del dataset, asegurando que cada imagen mencionada en los archivos CSV exista en las carpetas correspondientes.
-   `etl_pizzas.py`: Realiza un proceso de Extracción, Transformación y Carga (ETL) para preparar los datasets finales. Redimensiona las imágenes y las organiza para los modelos de detección (YOLO) y clasificación (ResNet).

### Aumentación de Datos (`procesamiento/Augmentar`)

-   `aumentar_imagenes.py`: Aplica transformaciones a las imágenes (rotaciones, volteos, cambios de brillo/contraste) para generar nuevas muestras de entrenamiento. Esto es útil para aumentar el tamaño de las clases minoritarias y mejorar el rendimiento del modelo.

### Entrenamiento de Modelos (`procesamiento/ScriptsEntrenamiento`)

-   `entrenar_yolo_clasificacion.py`: Script principal para entrenar 5 modelos de clasificación independientes con YOLOv8, uno para cada característica de calidad (bordes, burbujas, distribución, grasa, horneado). Prepara la estructura de directorios que YOLO necesita y lanza el entrenamiento.
-   `predecir_pizza_yolo.py`: Carga los 5 modelos `.pt` entrenados y los utiliza para realizar una predicción completa sobre una nueva imagen de pizza, mostrando la clase y la confianza para cada característica.

## Plan de Pruebas del Frontend (No implementado)

A continuación se detallan las pruebas funcionales críticas que se deben implementar para asegurar la calidad y el correcto funcionamiento de la interfaz de usuario.

### Módulo de Carga de Imágenes

-   **Prueba 1: Carga de una sola imagen válida.**
    -   **Objetivo:** Verificar que un usuario puede seleccionar y cargar una única imagen de pizza en formato válido (JPG, PNG).
    -   **Pasos:**
        1.  Hacer clic en el área de carga o en el botón "Seleccionar Imagen".
        2.  Elegir un archivo de imagen válido.
        3.  Verificar que la imagen se previsualiza correctamente en la interfaz.
        4.  Hacer clic en "Analizar".
    -   **Resultado esperado:** La imagen se envía al backend y la aplicación navega a la página de resultados o muestra un indicador de carga.

-   **Prueba 2: Intento de carga de múltiples imágenes.**
    -   **Objetivo:** Asegurar que la interfaz solo permita la carga de una imagen a la vez.
    -   **Pasos:**
        1.  Intentar seleccionar múltiples archivos de imagen en el diálogo de selección.
    -   **Resultado esperado:** El sistema solo acepta el primer archivo seleccionado o muestra un mensaje indicando que solo se permite una imagen.

-   **Prueba 3: Carga de un tipo de archivo no válido.**
    -   **Objetivo:** Comprobar que la aplicación maneja correctamente los intentos de carga de archivos no soportados.
    -   **Pasos:**
        1.  Intentar cargar un archivo que no sea una imagen (ej. un `.txt` o `.pdf`).
    -   **Resultado esperado:** La aplicación muestra un mensaje de error claro indicando que el tipo de archivo no es válido y no intenta procesarlo.

### Visualización de Resultados

-   **Prueba 4: Visualización correcta de los resultados del análisis.**
    -   **Objetivo:** Verificar que los resultados del análisis de calidad de la pizza se muestran de forma clara y precisa.
    -   **Pasos:**
        1.  Después de un análisis exitoso, navegar a la página de resultados.
        2.  Comprobar que se muestran las puntuaciones de cada característica (bordes, burbujas, distribución, etc.).
        3.  Verificar que los gráficos (si los hay) se renderizan correctamente con los datos recibidos.
    -   **Resultado esperado:** Toda la información del análisis es visible, legible y corresponde a los datos proporcionados por el backend.

-   **Prueba 5: Manejo de un estado de error del backend.**
    -   **Objetivo:** Asegurar que el frontend muestra un mensaje de error amigable si el backend falla al procesar la imagen.
    -   **Pasos:**
        1.  Simular una respuesta de error 500 del endpoint de análisis del backend.
    -   **Resultado esperado:** La aplicación no se bloquea y muestra un mensaje como "Error al analizar la imagen. Por favor, inténtalo de nuevo más tarde."

### Historial de Análisis

-   **Prueba 6: Acceso y visualización del historial.**
    -   **Objetivo:** Comprobar que el usuario puede acceder al historial de análisis y que los datos se muestran correctamente.
    -   **Pasos:**
        1.  Navegar a la sección "Historial".
        2.  Verificar que se muestra una lista o tabla con los análisis previos.
    -   **Resultado esperado:** La tabla contiene entradas para cada análisis guardado, mostrando información clave como la fecha, la imagen en miniatura y la puntuación general.

-   **Prueba 7: Paginación o scroll infinito en el historial.**
    -   **Objetivo:** Asegurar que el historial es navegable si contiene una gran cantidad de registros.
    -   **Pasos:**
        1.  Poblar el historial con un número elevado de análisis (ej. 50+).
        2.  Navegar por la lista hacia abajo.
    -   **Resultado esperado:** El sistema carga más resultados a medida que el usuario se desplaza (scroll infinito) o proporciona controles de paginación que funcionan correctamente.
