Para la muestra:

muestra = {
    "Inches": 15.6,
    "Ram": 16,
    "Weight": 2.2,
    "TotalStorageGB": 1000, 
    "ppi": 141,            
    "Has_dedicated_gpu": 1  
}

precio = 1644.21 euros

Sí, el resultado tiene sentido.

Según los gráficos:

El precio aumenta con más RAM, mayor almacenamiento, presencia de GPU dedicada y mayor ppi.
La mayoría de los precios están entre 500 y 2000 euros, y la muestra tiene características de gama media-alta (15.6", 16GB RAM, 1000GB almacenamiento, GPU dedicada).
El precio predicho (1644.21 euros) está dentro del rango esperado para laptops con estas características.

¿Qué pasaría si modificas una o más variables?

Si bajas la RAM a 8GB, el precio debería disminuir, porque la RAM tiene fuerte correlación positiva con el precio.
Si quitas la GPU dedicada (Has_dedicated_gpu = 0), el precio también bajaría, ya que las laptops con GPU dedicada suelen ser más caras.
Si aumentas el ppi (mejor pantalla), el precio debería subir.
Si reduces el almacenamiento, el precio bajaría, aunque el efecto sería menor que el de la RAM o la GPU.
En resumen:
El modelo responde a los cambios en las variables según lo aprendido del dataset. Modificar una variable relevante hará que el precio predicho cambie en la dirección esperada.