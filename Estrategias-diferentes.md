K-Fold Cross Validation

K-Fold es una estrategia donde partimos el dataset en K partes iguales (llamadas folds).
Entrenamos el modelo K veces, pero cada vez usamos un fold distinto para validación y los otros K-1 para entrenamiento.
Al final, hacemos un promedio de las métricas (RMSE, R², etc.), lo que nos da una medida más estable de cómo se comporta el modelo.

Ventajas:
	•	Usa todos los datos para entrenamiento y validación, en diferentes rondas.
	•	Reduce el riesgo de que un “mal split” haga ver mal a un modelo.
	•	Ideal cuando el dataset no es gigante y queremos sacar el máximo provecho de los datos.

⸻

Leave-One-Out Cross Validation (LOOCV)

LOOCV es como K-Fold pero extremo:
	•	Cada fold tiene solo 1 dato para validación y el resto para entrenamiento.
	•	Si el dataset tiene 1300 filas, entrenaríamos el modelo 1300 veces (muy pesado para modelos grandes).

Ventajas:
	•	Usa casi todos los datos para entrenar en cada iteración, lo que da una evaluación muy precisa.
	•	Muy útil en datasets pequeños porque aprovecha al máximo la información.

⸻

Aplicación a Nuestro Dataset

Nuestro dataset tiene ~1300 filas, así que:
	•	K-Fold (ej. K=5 o K=10) es perfectamente aplicable y sería una mejor estimación de generalización.
	•	LOOCV funcionaría, pero sería mucho más lento porque habría que entrenar el modelo más de mil veces. Para un proyecto de clase puede servir, pero no es práctico en producción.

⸻

Beneficios Frente a Train/Val/Test

El esquema clásico (70/15/15) depende del azar del split. Si justo los datos de validación tienen valores raros, el modelo puede parecer peor de lo que es.
Con K-Fold y LOOCV:
	•	Reducimos varianza en la evaluación (más estable).
	•	Aprovechamos más datos para entrenar, lo que mejora la calidad del modelo.
	•	Nos da más confianza para elegir qué modelo es mejor.