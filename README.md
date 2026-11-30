# Clasificacion-Razas-Bovinas-ResNet50
Clasificación de cinco razas bovinas mediante técnicas de visión por computadora y aprendizaje, utilizando ResNet50, Transfer Learning, PyTorch y OpenCV.

## Descripción del proyecto

Proyecto desarrollado para la asignatura Taller de Introducción a Visión por Computadora de la Universidad del Bío-Bío.

El objetivo es implementar un modelo de aprendizaje capaz de identificar y clasificar cinco razas bovinas mediante Transfer Learning, utilizando la arquitectura ResNet50.

## Clases de clasificación

- Guernsey cattle
- Hereford
- Holstein
- Jersey
- Overo Colorado

## Tecnologías utilizadas

- Python
- PyTorch
- Torchvision
- OpenCV
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Pillow
- Roboflow
- Google Colab
  
## Configuración del entorno de entrenamiento

Para el entrenamiento del modelo ResNet50 se establecieron
los siguientes parámetros, con el propósito de garantizar
la reproducibilidad del experimento.

| Parámetro | Configuración |
|---|---|
| Semilla (Seed) | 42 |
| Épocas (Epochs) | 10 |
| Batch size | 8 |
| Tamaño de imagen | 632 × 632 píxeles |
| Tasa de aprendizaje (Learning rate) | 0.00001 (1e-5) |

### Cantidad de imágenes por raza bovina

| Raza bovina | Cantidad de imágenes |
|---|---:|
| Guernsey cattle | 200 |
| Hereford | 200 |
| Jersey | 196 |
| Holstein | 192 |
| Overo Colorado | 182 |
| **Total** | **970** |

### Distribución del conjunto de datos

| Conjunto | Porcentaje |
|---|---:|
| Entrenamiento | 70 % |
| Validación y prueba | 30 % |
| Total | 100 % |


## Acceso al conjunto de datos

El conjunto de datos utilizado para el entrenamiento y evaluación del modelo ResNet50 se encuentra alojado en la plataforma Roboflow, correspondiente a la versión 4 del proyecto Clasificación de Razas Bovinas.

**Dataset:** [Clasificación de Razas Bovinas – Roboflow V4](https://app.roboflow.com/claudia-jimena-sobino-sobino/clasificacion-de-razas-bovinas/4)

El conjunto de datos considera cinco clases:

- Guernsey cattle.
- Hereford.
- Holstein.
- Jersey.
- Overo Colorado.

## Instrucciones para descargar y ejecutar el proyecto

### 1. Descargar el repositorio de GitHub

1. Ingresar al repositorio de GitHub del proyecto.
2. Presionar el botón verde **Code**.
3. Seleccionar la opción **Download ZIP**.
4. Descomprimir el archivo descargado en el computador.
5. Identificar el archivo `Proyecto.ipynb`, correspondiente al notebook del proyecto.

### 2. Cargar el proyecto en Google Colab

1. Ingresar a [Google Colab](https://colab.research.google.com/).
2. Iniciar sesión con una cuenta de Google.
3. Seleccionar **Archivo → Subir notebook**.
4. Seleccionar el archivo `Proyecto.ipynb` descargado anteriormente.
5. Esperar a que se cargue el notebook.

### 3. Configurar el entorno de ejecución

Para optimizar el entrenamiento del modelo, se recomienda utilizar una GPU.

1. Seleccionar **Entorno de ejecución**.
2. Presionar **Cambiar tipo de entorno de ejecución**.
3. Seleccionar **GPU T4**, si se encuentra disponible.
4. Guardar los cambios.

### 4. Obtener el conjunto de datos

1. Ingresar al enlace del dataset alojado en Roboflow.
2. Iniciar sesión o crear una cuenta.
3. Acceder a la versión 4 del conjunto de datos.
4. Seleccionar la opción de descarga del dataset.
5. Seleccionar el formato de clasificación compatible con PyTorch.
6. Obtener el código de descarga proporcionado por Roboflow.
7. Incorporar el código en la sección de descarga del dataset del notebook.

Cada usuario deberá utilizar su propia clave API de Roboflow cuando corresponda.

Como alternativa, se puede utilizar el conjunto de datos disponible en formato ZIP dentro del repositorio de GitHub. Para ello, se debe descargar el archivo comprimido, cargarlo directamente en Google Colab y descomprimirlo en el entorno de ejecución. Posteriormente, será necesario modificar las rutas de acceso al conjunto de datos en el notebook, asegurándose de que correspondan a las carpetas de entrenamiento (train), validación (valid) y prueba (test).

Esta segunda alternativa permite ejecutar el proyecto sin necesidad de contar con una cuenta ni una clave API de Roboflow.

### 5. Ejecutar el proyecto

Una vez configurado el entorno y el acceso al conjunto de datos, se deben ejecutar las celdas del notebook de manera secuencial.

El notebook contempla las siguientes etapas:

- Importación de librerías.
- Obtención y preparación del conjunto de datos.
- Redimensionamiento de imágenes a 632 × 632 píxeles.
- Normalización de imágenes.
- Configuración del modelo ResNet50.
- Entrenamiento mediante Transfer Learning.
- Almacenamiento del mejor modelo entrenado.
- Evaluación mediante matriz de confusión.
- Reporte de métricas de clasificación.
- Inferencia con imágenes externas.
- Visualización de las predicciones mediante OpenCV.

### 6. Clasificar una imagen nueva

Para realizar una predicción con una imagen propia, se debe cargar la fotografía en Google Colab y modificar la ruta de la imagen en la sección de inferencia.

```python
img_path = "/content/Vaca.jpeg"
```

Posteriormente, se debe ejecutar la celda correspondiente. El sistema mostrará la imagen junto con la raza bovina predicha y su porcentaje de confianza mediante OpenCV.

Si se dispone de los pesos del modelo previamente entrenado, es posible realizar la inferencia sin ejecutar nuevamente el entrenamiento.

## Resultados

El modelo se evalúa utilizando las métricas de accuracy, precision, recall y F1-score, junto con una matriz de confusión que permite identificar los errores de clasificación.

### Matriz de confusión

![Matriz de confusión](Matriz_confusion.png)

### Métricas de clasificación

![Métricas de clasificación](Metricas.png)

## Limitaciones

El modelo puede presentar dificultades al clasificar razas con características físicas similares o imágenes capturadas bajo condiciones diferentes a las presentes en el conjunto de entrenamiento.

## Ejemplo 

A continuación, se presenta un ejemplo de clasificación 
realizado con el modelo ResNet50 sobre una imagen externa 
al conjunto de datos original.

Mediante OpenCV se visualiza la raza bovina predicha 
y su correspondiente porcentaje de confianza.

![Resultado](Prueba.png)


