<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/ed2e624e-1846-4c3c-b006-9abee506afbe" />

Forma de la distribución: El precio de las laptops no es uniforme; la mayoría se concentra entre 500 y 1500 euros, y hay pocos casos de precios muy altos. Esto indica que el problema tiene una distribución sesgada (no normal), lo que puede afectar el rendimiento de los modelos y la interpretación de métricas como el RMSE.

Presencia de outliers: Hay laptops con precios muy altos (más de 3000 euros), que pueden influir en el entrenamiento y hacer que el modelo se ajuste peor a la mayoría de los datos.

Rango de valores: Saber el rango y la concentración de precios ayuda a entender qué valores son razonables para una predicción y a detectar posibles errores o predicciones fuera de contexto.

Importancia para la evaluación: Permite elegir métricas adecuadas y decidir si es necesario transformar la variable objetivo (por ejemplo, usar logaritmo de precios) para mejorar la estabilidad y precisión del modelo.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/a4e56eda-a9c6-4f2c-a8b8-c232d2c8e20b" />

Permite identificar el rango central de precios (entre el primer y tercer cuartil), donde se concentra la mayoría de los datos.
Muestra la mediana, que indica el valor típico de los precios.
Revela la presencia de outliers: laptops con precios mucho más altos que el resto, representados por los puntos fuera de los "bigotes".
Ayuda a visualizar la asimetría de la distribución: el boxplot está sesgado hacia la derecha, lo que indica que hay más laptops con precios bajos y algunos casos con precios muy altos.

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/6b0cc438-1e05-4031-8e06-1b9fdea3611e" />

Frecuencia de valores: Muestra cuántas laptops tienen cada cantidad de RAM. La mayoría tiene 8GB, seguida de 4GB y 16GB. Esto indica que el modelo aprenderá principalmente de estos valores frecuentes.
Variedad y outliers: Se observan algunos valores poco comunes (2GB, 6GB, 12GB, 24GB, 32GB, 64GB), que pueden considerarse outliers o casos especiales. El modelo podría tener más dificultad para predecir precios de laptops con estas cantidades de RAM.
Importancia para el modelo: Saber la distribución ayuda a entender qué tan relevante es la RAM para la predicción del precio y si el modelo puede generalizar bien para valores poco frecuentes.

<img width="1000" height="800" alt="image" src="https://github.com/user-attachments/assets/afb38d92-3291-420d-805a-2636c80c200c" />

Permite identificar qué variables tienen mayor relación con el precio (Price_euros). Por ejemplo, la RAM (0.74), el ppi (0.47) y la presencia de GPU dedicada (0.18) muestran correlaciones positivas con el precio, lo que indica que suelen influir en el valor de la laptop.
Ayuda a seleccionar las variables más relevantes para el modelo, descartando aquellas con baja correlación (por ejemplo, el peso o el almacenamiento tienen correlaciones bajas).
Muestra relaciones entre variables independientes, lo que permite detectar posibles redundancias o multicolinealidad (por ejemplo, Inches y Weight están muy correlacionados).
Facilita la interpretación de los resultados y la explicación de las predicciones del modelo.
Indica si puede ser útil transformar variables (por ejemplo, el logaritmo del precio tiene alta correlación con el precio original).


<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/fd6a7cc1-91a7-4b9a-9211-f72154c67d1d" />

Se observa que la relación no es lineal, sino exponencial: al aumentar el logaritmo del precio, el precio real crece mucho más rápido.
Esto indica que transformar la variable objetivo usando logaritmo puede ayudar a estabilizar la varianza y mejorar el ajuste de los modelos de ML, especialmente los lineales.
La transformación logarítmica puede hacer que los errores sean más uniformes y que el modelo sea menos sensible a los valores extremos (outliers).
La gráfica también muestra cómo se ajusta una regresión lineal sobre los datos transformados, lo que ayuda a visualizar si el modelo lineal es adecuado o si se necesita un modelo más flexible.

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/01bf8dac-fd2d-40f3-9776-a31be51060a7" />

Se observa una clara tendencia positiva: a mayor RAM, el precio suele ser más alto. Esto indica que la RAM es una variable importante para predecir el precio.
La línea de regresión refuerza esta relación, mostrando que el modelo puede captar bien el efecto de la RAM sobre el precio.
Hay dispersión y algunos outliers (laptops con mucha RAM y precios extremos), pero la tendencia general es consistente.
Permite visualizar que la mayoría de los datos están en rangos bajos y medios de RAM, pero los valores altos de RAM suelen asociarse a precios elevados.

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/0af78a79-7692-44da-96fb-0c3b2f454634" />

Se observa una tendencia positiva: a mayor ppi, el precio tiende a ser más alto. Esto indica que las laptops con pantallas de mayor calidad suelen ser más caras.
La dispersión de los puntos muestra que, aunque hay una relación, no es perfecta; otros factores también influyen en el precio.
La línea de regresión ayuda a visualizar la correlación y confirma que el ppi es una variable relevante para predecir el precio.
Permite identificar posibles outliers, como laptops con ppi muy alto y precios extremos.

<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/a68c0c6f-36f3-43b9-9bf7-d64dfb31cb51" />

La tendencia es ligeramente positiva, pero débil: a mayor peso, el precio tiende a subir un poco, aunque la relación no es fuerte.
Hay mucha dispersión en los datos, lo que indica que el peso no es un factor determinante para el precio.
La línea de regresión es casi horizontal, mostrando que el peso tiene poca influencia directa en el precio comparado con otras variables como RAM o ppi.
Permite ver que la mayoría de las laptops pesan entre 1 y 2.5 kg, y que los precios varían mucho dentro de ese rango.