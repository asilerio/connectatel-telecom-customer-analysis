# Análisis de uso de clientes — ConnectaTel

## 1. Objetivo del proyecto

El objetivo de este proyecto es analizar cómo utilizan los clientes de ConnectaTel los servicios de llamadas y mensajes. El análisis busca identificar patrones de uso, segmentos de clientes, valores atípicos y oportunidades para mejorar la oferta comercial y la experiencia del usuario.

## 2. Datasets utilizados

El proyecto utiliza tres archivos:

- `plans.csv`: contiene la información de los planes, incluyendo precio mensual, minutos y mensajes incluidos, datos incluidos y costos por excedente.
- `users_latam.csv`: contiene información de los clientes, como identificador, edad, ciudad, fecha de registro, plan contratado y fecha de cancelación.
- `usage.csv`: contiene los registros de uso de llamadas y mensajes, incluyendo usuario, tipo de actividad, fecha, duración y longitud del mensaje.

## 3. Etapas del análisis realizadas

El análisis se desarrolló en las siguientes etapas:

1. Carga y exploración inicial de los tres datasets.
2. Revisión de dimensiones, tipos de datos y valores faltantes.
3. Identificación de sentinels, como `-999` en `age` y `?` en `city`.
4. Conversión y validación de las columnas de fecha.
5. Corrección de valores inválidos y fechas fuera de rango.
6. Revisión de los valores nulos en `duration` y `length` según el tipo de uso.
7. Agrupación del uso por usuario para calcular mensajes, llamadas y minutos acumulados.
8. Integración de la información de uso con los datos de clientes.
9. Cálculo de estadísticas descriptivas.
10. Creación de histogramas, boxplots y gráficos de segmentación.
11. Detección de outliers mediante el método IQR.
12. Segmentación de clientes por nivel de uso y grupo de edad.
13. Elaboración de conclusiones y recomendaciones comerciales.

## 4. Cómo ejecutar el notebook

### Opción A: Google Colab

1. Descarga el archivo `.ipynb` desde este repositorio.
2. Abre [Google Colab](https://colab.research.google.com/).
3. Selecciona **Archivo → Subir notebook**.
4. Carga el archivo `.ipynb`.
5. Coloca los archivos CSV en una carpeta llamada `datasets`.
6. Si es necesario, ajusta las rutas de lectura de los archivos en la primera sección del notebook.
7. Ejecuta las celdas en orden utilizando **Entorno de ejecución → Ejecutar todas**.

### Opción B: Jupyter Notebook

1. Clona o descarga este repositorio.
2. Instala las librerías necesarias.
3. Coloca los archivos CSV en la carpeta correspondiente.
4. Abre el notebook desde Jupyter Notebook o JupyterLab.
5. Ejecuta las celdas en orden.

Las principales librerías utilizadas son:

- `pandas`
- `numpy`
- `seaborn`
- `matplotlib`

## 5. Guía breve de reproducción

Para reproducir el análisis:

1. Descarga o clona este repositorio.
2. Verifica que los archivos `plans.csv`, `users_latam.csv` y `usage.csv` estén disponibles en la carpeta `datasets`.
3. Abre el notebook en Google Colab o Jupyter Notebook.
4. Ejecuta primero la sección de importación y carga de archivos.
5. Ejecuta las celdas en orden, desde la exploración inicial hasta el análisis ejecutivo.
6. Revisa los resultados de las tablas, gráficos, segmentaciones y conclusiones.

## Principales hallazgos

- La mayoría de los usuarios pertenece al segmento de uso medio.
- El grupo de edad más numeroso es el de adultos.
- Los promedios de llamadas y minutos son similares entre los planes Básico y Premium.
- Se identificaron outliers en la cantidad de mensajes, llamadas y minutos acumulados.
- Los usuarios de alto uso representan una oportunidad para ofrecer paquetes adicionales o migraciones de plan.
- Los resultados deben interpretarse considerando que el uso fue acumulado durante el periodo registrado de 2024, mientras que los beneficios de los planes son mensuales.
