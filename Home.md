# 1. Introducción

En el presente trabajo se generó una aplicación de inteligencia artificial utilizando librerías de software libre y herramientas colaborativas. El proyecto se fundamenta en el uso de dos conjuntos de datos de diferente tipo: un archivo CSV llamado "Restaurant_Scores_-_LIVES_Standard" y un archivo de tipo SQLite llamado "sfscores.sqlite". Estos archivos corresponden a inspecciones sanitarias en restaurantes de la ciudad de San Francisco, California.

Mediante procesos de limpieza y depuración de los datos, se consolidaron ambos conjuntos en un solo archivo denominado "Restaurant.csv". Este archivo unificado sirvió como base para la creación de diversas visualizaciones que facilitan la interpretación de los resultados, permitiendo obtener información valiosa sobre el estado de los restaurantes y sus prácticas de higiene.

El objetivo principal del proyecto fue analizar y visualizar los datos de las inspecciones sanitarias, proporcionando información que puede ser utilizada para mejorar la calidad y seguridad alimentaria en los establecimientos de San Francisco. Este trabajo demuestra cómo la integración de diferentes fuentes de datos y el uso de herramientas de análisis avanzadas pueden ofrecer una visión más completa y útil para la toma de decisiones.


# 2. Marco teórico de las tecnologías/librerías usadas

La plataforma utilizada para el desarrollo del presente trabajo se basó en Jupyter Notebook-entorno local.

Jupyter Notebook es un entorno de desarrollo interactivo que permite ejecutar código en vivo a través del navegador web. Facilita la visualización de gráficos y fórmulas al escribir los comandos deseados en celdas, ahorrando tiempo y ayudando a evitar errores. Es utilizado en aprendizaje automático, por ejemplo, para crear redes neuronales, y es popular entre científicos de datos y programadores de Python.

Jupyter Notebook ofrece un entorno ideal para la ciencia de datos y la simulación numérica, permitiendo a los usuarios escribir, documentar y ejecutar código, visualizar datos, realizar cálculos y ver resultados en una sola interfaz. La fase de prototipado se beneficia de la organización del código en celdas independientes, lo que permite probar bloques de código por separado. Además, Jupyter es flexible gracias a sus múltiples kernels, no limitándose a Python. Sus principales usos incluyen la depuración de datos, modelización estadística, creación y entrenamiento de modelos de aprendizaje automático, y visualización de datos.

Librerías y Herramientas Utilizadas

* SQLite.- Es una biblioteca de software que proporciona una base de datos relacional ligera y autocontenida. Es especialmente útil para almacenar y gestionar datos de tamaño pequeño a mediano sin necesidad de configurar un servidor de bases de datos completo.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/94dd94b3-d947-4c52-b762-45b5241e5bc6)


* Pandas.- Es una librería de Python para la manipulación y análisis de datos. Ofrece estructuras de datos flexibles, como DataFrames, que permiten manejar y operar con datos de manera eficiente y sencilla. Es fundamental para la limpieza y transformación de datos.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/6171e1e3-2c29-4eac-84c2-f406d589f8cf)

* NumPy.- Es una librería de Python para computación científica. Proporciona soporte para matrices y grandes arreglos multidimensionales, junto con una amplia colección de funciones matemáticas para operar con estos arreglos de manera eficiente.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/ae83e7c6-0d59-4127-8789-37a865bad5a8)

* Seaborn.- Es una librería de visualización de datos basada en Matplotlib. Ofrece una interfaz de alto nivel para dibujar gráficos estadísticos atractivos y bien informados. Es especialmente útil para visualizar distribuciones de datos y relaciones entre variables.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/2b9d7010-2b49-4c27-b467-423d630375fa)

* Matplotlib.- Es una librería de Python para la creación de gráficos estáticos, animados e interactivos. Es altamente configurable y se utiliza para generar una amplia variedad de gráficos, desde simples diagramas de líneas hasta complejas visualizaciones 3D.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/817a821b-a29a-469e-9b18-b975b31e8cfa)

* Bokeh.- Es una librería de visualización de datos interactiva que permite crear gráficos y dashboards atractivos en el navegador web. Es ideal para construir visualizaciones interactivas que facilitan la exploración y el análisis de datos.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/32655180-6254-4931-b9bd-5bec33795011)

* Pygwlaker.- Es una librería de Python diseñada para facilitar la creación de visualizaciones de datos interactivas y exploratorias. Su nombre combina "Python" y "Grafana", ya que toma inspiración de las capacidades de visualización y análisis de datos de Grafana, pero está diseñada para integrarse fácilmente con el ecosistema de Python.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/15021e59-14f7-4817-8194-bfdb32ca11c1)

Estas herramientas no solo simplifican el proceso de análisis de datos, sino que también permiten comunicar de manera efectiva los resultados obtenidos, brindando así una mayor comprensión y capacidad de toma de decisiones basada en datos.

# 3. Descripción del dataset usado

**DATASETS UTILIZADOS PARA EL ANÁLISIS**

**1.- Archivo Sqlite**
El uso de una base de datos estructurada como Sqlite proporciona una manera eficiente de almacenar y consultar grandes volúmenes de datos, lo cual es crucial en el contexto de las inspecciones sanitarias de restaurantes en San Francisco, California. La estructura de la base de datos permite organizar la información de manera que sea fácil de acceder y procesar, lo que es fundamental para garantizar la seguridad alimentaria y el cumplimiento de los reglamentos sanitarios.

El dataset SQLITE utilizado en este trabajo proporciona una visión detallada de las inspecciones sanitarias realizadas en los negocios de restaurantes. Cada fila del conjunto de datos representa una inspección específica, identificada por un business_id único que permite rastrear el historial de inspecciones de cada negocio. Además de la identificación del negocio, el dataset incluye información sobre el tipo de violación al reglamento sanitario encontrada durante la inspección, el nivel de riesgo asociado y una descripción detallada de la violación.

Este enfoque estructurado y detallado no solo facilita el seguimiento y la gestión de las inspecciones sanitarias, sino que también proporciona una base sólida para el análisis de tendencias y la identificación de áreas de mejora en la seguridad alimentaria. A continuación un resumen del archivo SQlite.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/7364c295-17ee-4987-9dc6-c9f3b4214975)

**2.-Archivo CSV**

El conjunto de datos tabular proporciona una visión integral de la diversa y vibrante escena de restaurantes en San Francisco, California. Con una estructura organizada y detallada, este conjunto de datos abarca una amplia gama de información sobre los negocios gastronómicos que operan en la ciudad. Cada fila representa un negocio individual, identificado por un número único y acompañado de datos clave como el nombre del establecimiento, su dirección precisa y las coordenadas geográficas que delimitan su ubicación exacta en el mapa de la ciudad.

A continuación, se desglosa la descripción de cada columna presente en el conjunto de datos:

**Identificación del Negocio (business_id):** Este atributo sirve como un identificador único para cada negocio en la base de datos, permitiendo una referencia inequívoca a lo largo de todo el conjunto de datos.

**Nombre del Negocio (business_name):** Esta columna contiene el nombre oficial o comercial del establecimiento gastronómico, proporcionando una identificación clara y reconocible para los clientes y las autoridades.

**Dirección (address):** Aquí se detalla la dirección física del restaurante, incluyendo el número de calle, nombre de la calle, y cualquier información adicional necesaria para localizar el negocio de manera precisa.

**Coordenadas Geográficas (latitude, longitude):** Estos atributos representan las coordenadas geográficas del negocio, expresadas en latitud y longitud, respectivamente. Esta información es fundamental para la representación cartográfica y la ubicación exacta del restaurante en el mapa de la ciudad.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/3596c3eb-12ee-4374-9bed-c482b79c862a)


# 4. Descripción de los pasos realizados en el proyecto

Para llevar a cabo el proyecto se procedió a tratar los datos para su análisis integrando su calidad, utilidad e integrida, de aceurdo a la explicación a continuación:

1.- Recopilación de datos: El primer paso es recopilar los datos "Restaurant_Scores_-_LIVES_Standard.csv" y sfscores.sqlite. Ambos archivos se escogieron debido a su relacion en un identificador unico para los negocios de comida en San Francisco.

2.- Para iniciar se procede con el análisis exploratorio de datos, se importan librerias necesarias para :
import numpy as np 
import pandas as pd 
import sqlite3
import matplotlib.pyplot
import seaborn as sns



# 5. Conclusiones

# 6. Bibliografía
