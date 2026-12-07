Análisis ConnectaTel

Objetivo del proyecto
Analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta el año 2024. Con el propósito de identificar patrones de consumo de llamadas y mensajes, detectar valores atípicos y segmentar a los clientes para proponer mejoras en los planes y estrategias de retención.

Datasets utilizados

plans.csv	Información de los planes Básico y Premium, precios mensuales, servicios incluidos y costos adicionales.
users_latam.csv	Información de los usuarios: identificador, nombre, edad, ciudad, fecha de registro, plan y fecha de cancelación.
usage.csv	Registros de llamadas y mensajes, identificador del usuario, tipo de servicio, fecha, duración y longitud del mensaje.


Etapas del análisis realizadas

1. Carga y exploración de datos: importación de los archivos CSV, revisión de dimensiones, tipos de datos y primeras filas.
2. Identificación de problemas de calidad: detección de valores nulos, sentinels y fechas fuera del periodo de análisis.
3. Limpieza de datos: sustitución del valor -999 en edad por la mediana, reemplazo de ? en ciudad por valores nulos y corrección de fechas posteriores a 2024. Revisión de los valores faltantes de duración y longitud según el tipo de servicio.
4. Resumen estadístico por usuario: agrupación de llamadas, mensajes y minutos registrados, combinación con la información de los clientes y revisión de la distribución de los planes.
5. Visualización y detección de outliers: elaboración de histogramas y boxplots, y aplicación del método del rango intercuartílico (IQR).
6. Segmentación de clientes: clasificación por edad (Joven, Adulto y Adulto Mayor) y nivel de uso (Bajo uso, Uso medio y Alto uso).
7. Análisis ejecutivo: interpretación de los resultados y elaboración de recomendaciones para mejorar la oferta de planes de ConnectaTel.

Herramientas utilizadas
- Python 3
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook o Google Colab

Cómo ejecutar el notebook en Google Colab

1. Descargar el archivo S7 Version-Estudiante-Project-ConnectaTel.ipynb del repositorio.
2. Acceder a Google Colab.
3. Seleccionar Archivo > Subir notebook y cargar el archivo .ipynb.
4. Desde el panel de archivos de Colab, crear una carpeta llamada datasets y subir los tres archivos CSV originales.
5. Ajustar únicamente las rutas de carga del notebook para que coincidan con la ubicación de los archivos
6. Seleccionar Entorno de ejecución > Ejecutar todo.

Guía de reproducción

Para reproducir el análisis de forma local, instalar las dependencias con el siguiente comando:
pip install pandas matplotlib seaborn notebook

Organizar los archivos de la siguiente manera:
connectatel-analysis/
├── README.md
├── S7 Version-Estudiante-Project-ConnectaTel.ipynb
└── datasets/
    ├── plans.csv
    ├── users_latam.csv
    └── usage.csv
Desde la carpeta principal del proyecto, ejecutar jupyter notebook, abrir el notebook y ajustar las rutas originales /datasets/ a rutas relativas datasets/ (sin la barra inicial). Ejecutar todas las celdas desde el inicio, en el orden establecido, utilizando los CSV originales. Revisar las tablas estadísticas, los gráficos, los límites IQR y los segmentos obtenidos para reproducir las conclusiones del análisis.
