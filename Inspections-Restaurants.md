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

2.- Para iniciar se procede con el análisis exploratorio de datos, se importan librerias necesarias para anañisis de cómputo, funciones matemáticas,análisis y manipulación de datos, exploración de archivos, creación de gráficos estadísticos, entre otros como se peude observar a contiuación :

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/3515a9a8-2939-40ef-bbce-345a8b8f85a2)

3.-  Se realiza una conexión a la base de datos SQLite, obtiene el nombre de todas las tablas en la base de datos, y luego itera sobre cada una de ellas para leer y mostrar todas las filas de cada tabla, utilizando pandas para manejar las consultas y la visualización de los datos.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/03c537a3-399a-4718-9672-fcbf1d713026)

4.-  Se realiza una consulta SQL para seleccionar todos los registros de la tabla inspections, ejecutar la consulta usando una conexión a la base de datos, y carga el resultado en un DataFrame de pandas llamado df. Finalmente, muestra el contenido del DataFrame.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/e5d6b17b-3d58-4c0c-b26f-6a08d5b7e805)

5.- Se realiza una consulta SQL para seleccionar todos los registros de la tabla Violations, ejecutar la consulta usando una conexión a la base de datos, y carga el resultado en un DataFrame de pandas llamado df2. Finalmente, muestra el contenido del DataFrame.

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/2c8c9b48-ca2e-4362-918c-8fa68ebcd0b9)

6.- Se procede a realizar operaciones de limpieza de datos en un DataFrame df2 utilizando las librerías pandas y numpy. Se eliminan los valores nulos y duplicados del archivo, se reemplazan los valores vacíos con nan. De esta manera se deja preparado el dataframe para su analisis posterior

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/da574180-07eb-4bf8-8535-b2db1854bbd4)

7.- Estas línea utilizan la función read_csv de la biblioteca pandas (pd) para leer un archivo CSV llamado "Restaurant_Scores_-_LIVES_Standard.csv" y cargar su contenido en un DataFrame de pandas llamado df3.
Se convierte la columna "inspection_date" de df3 de una cadena de texto a un objeto de tipo datetime. El formato de la fecha y hora está especificado por date_format.y se elimina las columnas que no son necesarias del DataFrame df3. Las columnas eliminadas son: "Analysis Neighborhoods", "Current Supervisor Districts", "Current Police Districts", "SF Find Neighborhoods", "Neighborhoods" y "business_phone_number". El parámetro axis=1 especifica que se están eliminando columnas (en lugar de filas).

![imagen](https://github.com/Edwiwi7/Trabajo-Grupo6/assets/166577898/23fbd73c-cee5-4335-b7ba-b01626790154)


df3`
```
Nos queda la dataframe:

<table border="1" class="dataframe">   <thead>     <tr style="text-align: right;">       <th></th>       <th>business_id</th>       <th>business_name</th>       <th>business_address</th>       <th>business_city</th>       <th>business_state</th>       <th>inspection_id</th>       <th>inspection_date</th>       <th>inspection_type</th>     </tr>   </thead>   <tbody>     <tr>       <th>0</th>       <td>835</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>1</th>       <td>905</td>       <td>Working Girls' Cafe'</td>       <td>0259 Kearny St</td>       <td>San Francisco</td>       <td>CA</td>       <td>905_20190415</td>       <td>2019-04-15</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>2</th>       <td>1203</td>       <td>TAWAN'S THAI FOOD</td>       <td>4403 GEARY Blvd</td>       <td>San Francisco</td>       <td>CA</td>       <td>1203_20170803</td>       <td>2017-08-03</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>3</th>       <td>1345</td>       <td>Cordon Bleu</td>       <td>1574 California St</td>       <td>San Francisco</td>       <td>CA</td>       <td>1345_20170928</td>       <td>2017-09-28</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>4</th>       <td>1352</td>       <td>LA TORTILLA</td>       <td>495 Castro St B</td>       <td>San Francisco</td>       <td>CA</td>       <td>1352_20180620</td>       <td>2018-06-20</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>...</th>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>     </tr>     <tr>       <th>53968</th>       <td>96202</td>       <td>Soma Eats 2</td>       <td>121 Spear St</td>       <td>San Francisco</td>       <td>CA</td>       <td>96202_20190408</td>       <td>2019-04-08</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>53969</th>       <td>65396</td>       <td>Carmelina's Cafe</td>       <td>1855 Folsom St</td>       <td>San Francisco</td>       <td>CA</td>       <td>65396_20170127</td>       <td>2017-01-27</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>53970</th>       <td>64835</td>       <td>Jane</td>       <td>2123 Fillmore St</td>       <td>San Francisco</td>       <td>CA</td>       <td>64835_20161205</td>       <td>2016-12-05</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>53971</th>       <td>1000</td>       <td>HEUNG YUEN RESTAURANT</td>       <td>3279 22nd St</td>       <td>San Francisco</td>       <td>CA</td>       <td>1000_20180608</td>       <td>2018-06-08</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>53972</th>       <td>27821</td>       <td>Duboce Park Cafe</td>       <td>2 Sanchez St</td>       <td>San Francisco</td>       <td>CA</td>       <td>27821_20180720</td>       <td>2018-07-20</td>       <td>Reinspection/Followup</td>     </tr>  </tbody> </table> <p>53973 rows × 8 columns</p> </div>

Asi mismo nos disponemos a eliminar los registro duplicados en el dataframe
```python
df3=df3.drop_duplicates() #limpiando filas que tengan valores duplicados
df3
```

<table border="1" class="dataframe">   <thead>     <tr style="text-align: right;">       <th></th>       <th>business_id</th>       <th>business_name</th>       <th>business_address</th>       <th>business_city</th>       <th>business_state</th>       <th>inspection_id</th>       <th>inspection_date</th>       <th>inspection_type</th>     </tr>   </thead>   <tbody>     <tr>       <th>0</th>       <td>835</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>1</th>       <td>905</td>       <td>Working Girls' Cafe'</td>       <td>0259 Kearny St</td>       <td>San Francisco</td>       <td>CA</td>       <td>905_20190415</td>       <td>2019-04-15</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>2</th>       <td>1203</td>       <td>TAWAN'S THAI FOOD</td>       <td>4403 GEARY Blvd</td>       <td>San Francisco</td>       <td>CA</td>       <td>1203_20170803</td>       <td>2017-08-03</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>3</th>       <td>1345</td>       <td>Cordon Bleu</td>       <td>1574 California St</td>       <td>San Francisco</td>       <td>CA</td>       <td>1345_20170928</td>       <td>2017-09-28</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>4</th>       <td>1352</td>       <td>LA TORTILLA</td>       <td>495 Castro St B</td>       <td>San Francisco</td>       <td>CA</td>       <td>1352_20180620</td>       <td>2018-06-20</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>...</th>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>     </tr>     <tr>       <th>53967</th>       <td>69194</td>       <td>Grandma's Deli &amp; Cafe</td>       <td>1551 Mission St</td>       <td>San Francisco</td>       <td>CA</td>       <td>69194_20190513</td>       <td>2019-05-13</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>53969</th>       <td>65396</td>       <td>Carmelina's Cafe</td>       <td>1855 Folsom St</td>       <td>San Francisco</td>       <td>CA</td>       <td>65396_20170127</td>       <td>2017-01-27</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>53970</th>       <td>64835</td>       <td>Jane</td>       <td>2123 Fillmore St</td>       <td>San Francisco</td>       <td>CA</td>       <td>64835_20161205</td>       <td>2016-12-05</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>53971</th>       <td>1000</td>       <td>HEUNG YUEN RESTAURANT</td>       <td>3279 22nd St</td>       <td>San Francisco</td>       <td>CA</td>       <td>1000_20180608</td>       <td>2018-06-08</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>53972</th>       <td>27821</td>       <td>Duboce Park Cafe</td>       <td>2 Sanchez St</td>       <td>San Francisco</td>       <td>CA</td>       <td>27821_20180720</td>       <td>2018-07-20</td>       <td>Reinspection/Followup</td>     </tr>   </tbody> </table> <p>26663 rows × 8 columns</p> </div>

Y por ultimo nos disponemos a unir los dos dataframes, previo a esto hacemos la conversion a formato string de la columna "business_id" con e fin de que la union con merge se haga efectiva y de acuerdo a esta columna, ya que es comun y que funciona como clave primaria.
Esta sección del código asegura que la columna business_id en ambos DataFrames (df2 y df3) sea del tipo str. Esto es necesario para evitar problemas de compatibilidad durante la unión de los DataFrames.
```python
# Convertir la columna 'business_id' a tipo str en ambos DataFrames
df2['business_id'] = df2['business_id'].astype(str)
df3['business_id'] = df3['business_id'].astype(str)`
# Realizar la unión del archivo SQLITE y CSv
dfu = pd.merge(df2, df3, on='business_id', how='right')
dfu
```

<table border="1" class="dataframe">   <thead>     <tr style="text-align: right;">       <th></th>       <th>business_id</th>       <th>ViolationTypeID</th>       <th>risk_category</th>       <th>description</th>       <th>business_name</th>       <th>business_address</th>       <th>business_city</th>       <th>business_state</th>       <th>inspection_id</th>       <th>inspection_date</th>       <th>inspection_type</th>     </tr>   </thead>   <tbody>     <tr>       <th>0</th>       <td>835</td>       <td>103139</td>       <td>Low Risk</td>       <td>Improper food storage</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>1</th>       <td>835</td>       <td>103133</td>       <td>Moderate Risk</td>       <td>Foods not protected from contamination</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>2</th>       <td>835</td>       <td>103144</td>       <td>Low Risk</td>       <td>Unapproved or unmaintained equipment or utensils</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>3</th>       <td>835</td>       <td>103124</td>       <td>Moderate Risk</td>       <td>Inadequately cleaned or sanitized food contact...</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>4</th>       <td>835</td>       <td>103154</td>       <td>Low Risk</td>       <td>Unclean or degraded floors walls or ceilings</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>...</th>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>     </tr>     <tr>       <th>128243</th>       <td>27821</td>       <td>103103</td>       <td>High Risk</td>       <td>High risk food holding temperature</td>       <td>Duboce Park Cafe</td>       <td>2 Sanchez St</td>       <td>San Francisco</td>       <td>CA</td>       <td>27821_20180720</td>       <td>2018-07-20</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>128244</th>       <td>27821</td>       <td>103144</td>       <td>Low Risk</td>       <td>Unapproved or unmaintained equipment or utensils</td>       <td>Duboce Park Cafe</td>       <td>2 Sanchez St</td>       <td>San Francisco</td>       <td>CA</td>       <td>27821_20180720</td>       <td>2018-07-20</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>128245</th>       <td>27821</td>       <td>103149</td>       <td>Low Risk</td>       <td>Wiping cloths not clean or properly stored or ...</td>       <td>Duboce Park Cafe</td>       <td>2 Sanchez St</td>       <td>San Francisco</td>       <td>CA</td>       <td>27821_20180720</td>       <td>2018-07-20</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>128246</th>       <td>27821</td>       <td>103145</td>       <td>Low Risk</td>       <td>Improper storage of equipment utensils or linens</td>       <td>Duboce Park Cafe</td>       <td>2 Sanchez St</td>       <td>San Francisco</td>       <td>CA</td>       <td>27821_20180720</td>       <td>2018-07-20</td>       <td>Reinspection/Followup</td>     </tr>     <tr>       <th>128247</th>       <td>27821</td>       <td>103139</td>       <td>Low Risk</td>       <td>Improper food storage</td>       <td>Duboce Park Cafe</td>       <td>2 Sanchez St</td>       <td>San Francisco</td>       <td>CA</td>       <td>27821_20180720</td>       <td>2018-07-20</td>       <td>Reinspection/Followup</td>     </tr>   </tbody> </table> <p>128248 rows × 11 columns</p> </div>

Luego de obtenido el dataframe unido bajo la calve columna "business_id" procedemos a la limpieza del dataframe generado siendo asi:

```python
#limpieza de datos vacìos
dfu.replace(r'^\s*$', np.nan, regex=True, inplace=True)
print("\nDataFrame después de reemplazar valores vacíos por NaN:")
#borrar valores nulos 
dfu=dfu.dropna() #limpiando filas que tengan valores nulos
dfu=dfu.drop_duplicates('business_id') #limpiando filas que tengan valores duplicados
dfu
```
<table border="1" class="dataframe">   <thead>     <tr style="text-align: right;">       <th></th>       <th>business_id</th>       <th>ViolationTypeID</th>       <th>risk_category</th>       <th>description</th>       <th>business_name</th>       <th>business_address</th>       <th>business_city</th>       <th>business_state</th>       <th>inspection_id</th>       <th>inspection_date</th>       <th>inspection_type</th>     </tr>   </thead>   <tbody>     <tr>       <th>0</th>       <td>835</td>       <td>103139</td>       <td>Low Risk</td>       <td>Improper food storage</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>14</th>       <td>905</td>       <td>103162</td>       <td>Low Risk</td>       <td>Other low risk violation</td>       <td>Working Girls' Cafe'</td>       <td>0259 Kearny St</td>       <td>San Francisco</td>       <td>CA</td>       <td>905_20190415</td>       <td>2019-04-15</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>18</th>       <td>1203</td>       <td>103154</td>       <td>Low Risk</td>       <td>Unclean or degraded floors walls or ceilings</td>       <td>TAWAN'S THAI FOOD</td>       <td>4403 GEARY Blvd</td>       <td>San Francisco</td>       <td>CA</td>       <td>1203_20170803</td>       <td>2017-08-03</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>22</th>       <td>1345</td>       <td>103132</td>       <td>Moderate Risk</td>       <td>Improper thawing methods</td>       <td>Cordon Bleu</td>       <td>1574 California St</td>       <td>San Francisco</td>       <td>CA</td>       <td>1345_20170928</td>       <td>2017-09-28</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>36</th>       <td>1352</td>       <td>103144</td>       <td>Low Risk</td>       <td>Unapproved or unmaintained equipment or utensils</td>       <td>LA TORTILLA</td>       <td>495 Castro St B</td>       <td>San Francisco</td>       <td>CA</td>       <td>1352_20180620</td>       <td>2018-06-20</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>...</th>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>     </tr>     <tr>       <th>123181</th>       <td>38182</td>       <td>103148</td>       <td>Low Risk</td>       <td>No thermometers or uncalibrated thermometers</td>       <td>Hotel Drisco</td>       <td>2901 Pacific Ave</td>       <td>San Francisco</td>       <td>CA</td>       <td>38182_20180109</td>       <td>2018-01-09</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>125316</th>       <td>66932</td>       <td>103154</td>       <td>Low Risk</td>       <td>Unclean or degraded floors walls or ceilings</td>       <td>Two Sisters Bar and Books</td>       <td>579 Hayes St</td>       <td>San Francisco</td>       <td>CA</td>       <td>66932_20180102</td>       <td>2018-01-02</td>       <td>Non-inspection site visit</td>     </tr>     <tr>       <th>125428</th>       <td>18399</td>       <td>103149</td>       <td>Low Risk</td>       <td>Wiping cloths not clean or properly stored or ...</td>       <td>Starbucks</td>       <td>3735 Buchanan St</td>       <td>San Francisco</td>       <td>CA</td>       <td>18399_20171219</td>       <td>2017-12-19</td>       <td>Routine - Unscheduled</td>     </tr>     <tr>       <th>126532</th>       <td>85908</td>       <td>103139</td>       <td>Low Risk</td>       <td>Improper food storage</td>       <td>Yummy Sticks</td>       <td>428 11th St</td>       <td>San Francisco</td>       <td>CA</td>       <td>85908_20170126</td>       <td>2017-01-26</td>       <td>Structural Inspection</td>     </tr>     <tr>       <th>126720</th>       <td>39050</td>       <td>103103</td>       <td>High Risk</td>       <td>High risk food holding temperature</td>       <td>Specialty's Cafe &amp; Bakery</td>       <td>505 Sansome St</td>       <td>San Francisco</td>       <td>CA</td>       <td>39050_20181025</td>       <td>2018-10-25</td>       <td>Routine - Unscheduled</td>     </tr>   </tbody> </table> <p>3679 rows × 11 columns</p> </div>

Para finalizar la preparacion de la data, agregamos 5 columnas al dataframe en base a la fecha de "inspection_date":

```python
#se agrega nuevas columnas en funcion al dataframe
dfu['mes'] = dfu['inspection_date'].dt.strftime('%B')#se muestra el mes de la inspeccion
dfu['día'] = dfu['inspection_date'].dt.strftime('%A')#se muestra el dia de la inspeccion
dfu['año'] = dfu['inspection_date'].dt.strftime('%Y')#se muestra el año de la inspeccion
dfu['Aprobado'] = dfu['risk_category'].apply(lambda x: x == 'Low Risk')#Evalua si aprueba de acuerdo al riesgo
dfu['Observación'] = dfu['risk_category'].apply(lambda x: x == 'Moderate Risk')#Evalua si està en observacion de acuerdo al riesgo
dfu['Clausurado'] = dfu['risk_category'].apply(lambda x: x == 'High Risk')#Evalua la clausura de acuerdo al riesgo
dfu
```

<table border="1" class="dataframe">   <thead>     <tr style="text-align: right;">       <th></th>       <th>business_id</th>       <th>ViolationTypeID</th>       <th>risk_category</th>       <th>description</th>       <th>business_name</th>       <th>business_address</th>       <th>business_city</th>       <th>business_state</th>       <th>inspection_id</th>       <th>inspection_date</th>       <th>inspection_type</th>       <th>mes</th>       <th>día</th>       <th>año</th>       <th>Aprobado</th>       <th>Observación</th>       <th>Clausurado</th>     </tr>   </thead>   <tbody>     <tr>       <th>0</th>       <td>835</td>       <td>103139</td>       <td>Low Risk</td>       <td>Improper food storage</td>       <td>Kam Po Kitchen</td>       <td>801 Broadway St</td>       <td>San Francisco</td>       <td>CA</td>       <td>835_20180917</td>       <td>2018-09-17</td>       <td>Routine - Unscheduled</td>       <td>September</td>       <td>Monday</td>       <td>2018</td>       <td>True</td>       <td>False</td>       <td>False</td>     </tr>     <tr>       <th>14</th>       <td>905</td>       <td>103162</td>       <td>Low Risk</td>       <td>Other low risk violation</td>       <td>Working Girls' Cafe'</td>       <td>0259 Kearny St</td>       <td>San Francisco</td>       <td>CA</td>       <td>905_20190415</td>       <td>2019-04-15</td>       <td>Routine - Unscheduled</td>       <td>April</td>       <td>Monday</td>       <td>2019</td>       <td>True</td>       <td>False</td>       <td>False</td>     </tr>     <tr>       <th>18</th>       <td>1203</td>       <td>103154</td>       <td>Low Risk</td>       <td>Unclean or degraded floors walls or ceilings</td>       <td>TAWAN'S THAI FOOD</td>       <td>4403 GEARY Blvd</td>       <td>San Francisco</td>       <td>CA</td>       <td>1203_20170803</td>       <td>2017-08-03</td>       <td>Routine - Unscheduled</td>       <td>August</td>       <td>Thursday</td>       <td>2017</td>       <td>True</td>       <td>False</td>       <td>False</td>     </tr>     <tr>       <th>22</th>       <td>1345</td>       <td>103132</td>       <td>Moderate Risk</td>       <td>Improper thawing methods</td>       <td>Cordon Bleu</td>       <td>1574 California St</td>       <td>San Francisco</td>       <td>CA</td>       <td>1345_20170928</td>       <td>2017-09-28</td>       <td>Routine - Unscheduled</td>       <td>September</td>       <td>Thursday</td>       <td>2017</td>       <td>False</td>       <td>True</td>       <td>False</td>     </tr>     <tr>       <th>36</th>       <td>1352</td>       <td>103144</td>       <td>Low Risk</td>       <td>Unapproved or unmaintained equipment or utensils</td>       <td>LA TORTILLA</td>       <td>495 Castro St B</td>       <td>San Francisco</td>       <td>CA</td>       <td>1352_20180620</td>       <td>2018-06-20</td>       <td>Routine - Unscheduled</td>       <td>June</td>       <td>Wednesday</td>       <td>2018</td>       <td>True</td>       <td>False</td>       <td>False</td>     </tr>     <tr>       <th>...</th>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>       <td>...</td>     </tr>     <tr>       <th>123181</th>       <td>38182</td>       <td>103148</td>       <td>Low Risk</td>       <td>No thermometers or uncalibrated thermometers</td>       <td>Hotel Drisco</td>       <td>2901 Pacific Ave</td>       <td>San Francisco</td>       <td>CA</td>       <td>38182_20180109</td>       <td>2018-01-09</td>       <td>Routine - Unscheduled</td>       <td>January</td>       <td>Tuesday</td>       <td>2018</td>       <td>True</td>       <td>False</td>       <td>False</td>     </tr>     <tr>       <th>125316</th>       <td>66932</td>       <td>103154</td>       <td>Low Risk</td>       <td>Unclean or degraded floors walls or ceilings</td>       <td>Two Sisters Bar and Books</td>       <td>579 Hayes St</td>       <td>San Francisco</td>       <td>CA</td>       <td>66932_20180102</td>       <td>2018-01-02</td>       <td>Non-inspection site visit</td>       <td>January</td>       <td>Tuesday</td>       <td>2018</td>       <td>True</td>       <td>False</td>       <td>False</td>     </tr>     <tr>       <th>125428</th>       <td>18399</td>       <td>103149</td>       <td>Low Risk</td>       <td>Wiping cloths not clean or properly stored or ...</td>       <td>Starbucks</td>       <td>3735 Buchanan St</td>       <td>San Francisco</td>       <td>CA</td>       <td>18399_20171219</td>       <td>2017-12-19</td>       <td>Routine - Unscheduled</td>       <td>December</td>       <td>Tuesday</td>       <td>2017</td>       <td>True</td>       <td>False</td>       <td>False</td>     </tr>     <tr>       <th>126532</th>       <td>85908</td>       <td>103139</td>       <td>Low Risk</td>       <td>Improper food storage</td>       <td>Yummy Sticks</td>       <td>428 11th St</td>       <td>San Francisco</td>       <td>CA</td>       <td>85908_20170126</td>       <td>2017-01-26</td>       <td>Structural Inspection</td>       <td>January</td>       <td>Thursday</td>       <td>2017</td>       <td>True</td>       <td>False</td>       <td>False</td>     </tr>     <tr>       <th>126720</th>       <td>39050</td>       <td>103103</td>       <td>High Risk</td>       <td>High risk food holding temperature</td>       <td>Specialty's Cafe &amp; Bakery</td>       <td>505 Sansome St</td>       <td>San Francisco</td>       <td>CA</td>       <td>39050_20181025</td>       <td>2018-10-25</td>       <td>Routine - Unscheduled</td>       <td>October</td>       <td>Thursday</td>       <td>2018</td>       <td>False</td>       <td>False</td>       <td>True</td>     </tr>   </tbody> </table> <p>3679 rows × 17 columns</p> </div>

Guardamos el dataframe generado en un archivo "Csv"
```python
#Dataframe final en CSV
dfu.to_csv('Restaurant.csv', index=False)`
```


# 5. Conclusiones

- Se ha logrado exitosamente la unión de un archivo SQLite y un archivo CSV utilizando la columna "business_id" como clave de unión. Esto sugiere que el proceso de combinación de datos fue efectivo y se logró integrar la información de ambos conjuntos de datos de manera coherente. En nuestro caso, la relación del campo "Business_id" nos ayudó a concatenar el campo "Inspection_id" y saber con su código cuáles restaurantes habían sido inspeccionados y los resultados que obtuvieron luego del proceso de inspección.

- Se utilizaron diversas librerías como Pandas, NumPy y Matplotlib para llevar a cabo el proceso de limpieza de datos y la unión de archivos. Esto indica que se aplicó un enfoque técnico y estructurado para manipular los conjuntos de datos, lo que podría haber mejoró la eficiencia y precisión del trabajo. Se menciona que se realizó una limpieza adecuada de los conjuntos de datos, lo que implica que se identificaron y corrigieron posibles errores, inconsistencias o datos faltantes.

- Se añadieron nuevas columnas al conjunto de datos final, incluyendo "día", "mes" y "año", así como evaluaciones de aprobación específicas para los diferentes restaurantes de San Francisco. Esto sugiere que se enriqueció el conjunto de datos con información adicional relevante para el análisis posterior.

- De acuerdo a las gráficas, se puede concluir que el estudio realizado muestra un análisis del riesgo que cada restaurante arroja después de la inspección. Esto revela que la mayoría de restaurantes tienen un bajo riesgo, por lo tanto, aprueban la inspección. Sin embargo, hay algunos en menor cantidad que requieren hacer cambios para mantenerse en operatividad. Mientras que un bajo índice muestra que no pueden seguir operando debido a sus niveles de riesgo de inocuidad. Este análisis proporciona una comprensión clara de la distribución del riesgo entre los restaurantes inspeccionados y sugiere áreas específicas donde se pueden enfocar las medidas correctivas para mejorar la seguridad alimentaria.

# 6. Bibliografía
## SQLite
- Hipp, D. R. (2000). SQLite. Recuperado de [https://www.sqlite.org/](https://www.sqlite.org/)

## Pandas
- McKinney, W. (2010). Data Structures for Statistical Computing in Python. En *Proceedings of the 9th Python in Science Conference* (pp. 51-56). DOI: [10.25080/Majora-92bf1922-00a](https://doi.org/10.25080/Majora-92bf1922-00a)

## NumPy
- Harris, C. R., Millman, K. J., van der Walt, S. J., Gommers, R., Virtanen, P., Cournapeau, D., ... & Oliphant, T. E. (2020). Array programming with NumPy. *Nature*, 585(7825), 357-362. DOI: [10.1038/s41586-020-2649-2](https://doi.org/10.1038/s41586-020-2649-2)

## Seaborn
- Waskom, M. L. (2021). seaborn: statistical data visualization. *Journal of Open Source Software*, 6(60), 3021. DOI: [10.21105/joss.03021](https://doi.org/10.21105/joss.03021)

## Matplotlib
- Hunter, J. D. (2007). Matplotlib: A 2D Graphics Environment. *Computing in Science & Engineering*, 9(3), 90-95. DOI: [10.1109/MCSE.2007.55](https://doi.org/10.1109/MCSE.2007.55)

## Bokeh
- Bokeh Development Team. (2018). Bokeh: Python library for interactive visualization. Recuperado de [https://bokeh.org/](https://bokeh.org/)

## Pywaker (Panel)
- HoloViz. (2021). Panel: A high-level app and dashboarding solution for Python. Recuperado de [https://panel.holoviz.org/](https://panel.holoviz.org/)

