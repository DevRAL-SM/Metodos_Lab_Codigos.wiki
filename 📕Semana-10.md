# Ejecución del código
Cargamos el código en Matlab [integración_númerica](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/matlab/integracion_numerica.m)
## Cálculo del valor real para la comparación
* Dado que la relación entre la Presión y el Volumen esta dada por la Ley de Boyle, suponiendo T° constante: **P(V) = C / V**, nuestro deber es hallar la constante C para obtener el valor real con el cual comparar los métodos obtenidos, para ello haremos uso de la regresión lineal sobre los mismos datos obtenidos del sensor:

![regresion_lineal](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_10/regresion_lineal.png)

## Integración Numérica e interpretación de resultados
* La tabla obtenida luego de ejecutar el código es esta:

![tabla](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_10/tabla_comparacion_integracion.png)

¿Cómo afecta el ruido de los datos experimentales a los métodos de orden superior a comparación con el trapecio?

Los algoritmos superiores asumen implícitamente que están integrando polinomios de mayor grado; si los puntos fluctúan debido a errores de medición empíricos, estas curvas teóricas tienden a oscilar exageradamente para intentar encajar en ese ruido, amplificando dramáticamente el error del área calculada. En contraste, el método del Trapecio Compuesto conecta las lecturas con líneas rectas simples, lo que evita por completo las oscilaciones artificiales y permite que el ruido aleatorio (las pequeñas variaciones hacia arriba y hacia abajo) tienda a promediarse y cancelarse al sumar todas las áreas de las franjas, haciéndolo un método mucho más robusto para datos "sucios".

¿La interpolación mediante Splines Cúbicos introdujo ventajas o desventajas en la precisión global?

Su ventaja clave fue habilitar el uso de algoritmos rígidos al construir curvas suaves para deducir los puntos intermedios que Gauss exigía matemáticamente. Sin embargo, su enorme desventaja frente a datos de laboratorio es que el spline es un método de ajuste "estricto": obliga a la curva a pasar por todos y cada uno de los puntos del Excel, asumiendo que son perfectos. Al hacerlo, el spline interpola e integra el ruido mismo, inventando pequeñas curvaturas irreales entre las mediciones imperfectas, lo que degrada la precisión de la integral numérica final en comparación con el modelo físico generalizado que calculado mediante la regresión lineal.