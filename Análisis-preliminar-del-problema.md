<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<h2>a. ¿Clasificación o regresión? Definición del <em>target</em></h2>

<p>Es un problema de regresión, porque la variable objetivo (target) es <strong>Price_euros</strong>, que es una variable numérica continua (el precio en euros). En la regresión, el modelo intenta predecir un valor numérico continuo, no asignar a clases discreta.</p>

<p><strong>Target (variable objetivo):</strong> <em>Price_euros</em></p>
<hr>
<h2>b. Clasificación de las características en tipos de variables</h2>
<p>Tomando las columnas que indicas:</p>

Columna | Tipo de variable | Detalles / categoría especial
-- | -- | --
Company | Categórica nominal | Marca del fabricante, sin orden inherente
Product | Categórica nominal | Marca + modelo, muy específicas
TypeName | Categórica nominal | Tipo de laptop (Notebook, Gaming, etc.)
Inches | Numérica continua | Tamaño de pantalla en pulgadas
ScreenResolution | Categórica nominal | Resolución de pantalla (por ejemplo “1920x1080”)
Cpu | Categórica nominal | Modelo de CPU, marca, etc.
Ram | Numérica continua | Cantidad de ram en el pc
Memory | Categórica / compuesta | Contiene tipos de memoria (HDD, SSD, capacidad etc.), podría separarse en varios atributos numéricos/categóricos
GPU | Categórica nominal | Modelo / tipo de GPU
OpSys | Categórica nominal | Sistema operativo
Weight | Numérica continua | Peso en kg
Price_euros | Numérica continua | Target, precio en euros

<hr>
<h2>c. Protocolo de adquisición / generación de datos</h2>
<p>No se encontró información oficial sobre el origen exacto de los datos.
Pero probablemente fueron recolectados mediante web scraping de sitios de comercio electrónico o comparadores de precios, extrayendo especificaciones técnicas y precios, para luego consolidarlos en el dataset.</p>
<hr>
</body></html><!--EndFragment-->
</body>
</html>
