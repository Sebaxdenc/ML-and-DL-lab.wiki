<img width="679" height="135" alt="image" src="https://github.com/user-attachments/assets/e71be75f-a3dc-4c31-bb4c-e4c62ef8c11e" />

El modelo que tuvo mejor desempeño fue la Red Neuronal Densa (DNN).

La DNN es un modelo de Deep Learning compuesto por varias capas de neuronas artificiales conectadas entre sí. En este caso, se utilizó una arquitectura con varias capas ocultas y funciones de activación ReLU, junto con capas de Dropout para evitar el sobreajuste.

Ventajas del modelo:

Puede capturar relaciones no lineales y complejas entre las características (como RAM, ppi, almacenamiento, etc.) y el precio.
Generaliza bien: su R² en validación (0.76) es alto y cercano al de entrenamiento, lo que indica que no se sobreajusta a los datos.
Es robusto ante la presencia de outliers y variables correlacionadas, gracias a su capacidad de aprendizaje profundo.

Por qué fue el mejor:

Logró el mayor R² en validación, lo que significa que explica mejor la variabilidad del precio en datos nuevos.
Mantuvo un buen equilibrio entre precisión y generalización, sin caer en overfitting.
En resumen, la DNN es adecuada para este problema porque puede modelar relaciones complejas y generalizar bien, lo que la hace confiable para predecir precios de laptops en producción.

▪ ¿Alguno presentó overfitting o underfitting? ¿Cómo lo detectó?
El Random Forest muestra signos de overfitting: su R² en entrenamiento (0.935) es mucho mayor que en validación (0.745), lo que indica que se ajusta demasiado a los datos de entrenamiento y pierde capacidad de generalización.
El kNN y la DNN tienen diferencias menores entre entrenamiento y validación, lo que indica mejor generalización y menos riesgo de overfitting.

▪ ¿Cuál seleccionaría para producción y por qué?
Seleccionaría la Red Neuronal Densa (DNN) para producción porque logra el mejor equilibrio entre desempeño en validación y generalización, con el mayor R² en validación y sin evidencia clara de overfitting. Esto la hace más confiable para predecir precios en nuevos datos.