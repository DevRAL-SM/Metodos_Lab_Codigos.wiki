# Ejecución del código
Los códigos en Python a ejecutar para la primera y segunda parte son: [Diferencias finitas](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/python/Diferencias_finitas.py) y [Derivación por interpolación](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/python/Derivacion_polinomio_interpolante.py), respectivamente.
## 1) Derivación Numérica por Diferencias Finitas Centradas
### Cálculo de la primera y segunda derivada para x = 2
Tablas generadas al ejecutar el código:

* Primera derivada:

![DFC_1D](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_7/DFC_primera_derivada.png)

* Segunda derivas:

![DFC_2D](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_7/DFC_segunda_derivada.png)

De las tablas podemos deducir que a medida que el h aumenta el error para ambos números de dígitos es igual hasta el punto en el que error llega aproximarse a una micra para 6 dígitos, aunque claramente observamos que para 8 dígitos el resultado es distinto. Sin embargo, si seguimos reduciendo el valor de h observamos como el error se ira incrementado, esto por la arquitectura de punto flotante de las computadoras modernas al restar números muy cercanos entre sí.

***

## 2) Derivación por Polinomio Interpolante
* Con la interpolación por Matrices podemos obtener una función polinomial la cual podemos derivar mecánicamente y evaluar para los puntos deseados:

![PI](https://github.com/DevRAL-SM/Metodos_Lab_Codigos/blob/main/assets/Semana_7/PI_resultados.png)

Hacer uso de este método, o en general para cualquier método de interpolación por polinomios, para obtener la derivada, es recomendable aplicarlo localmente; puesto que, en particular para este método, con un grado mayor de seis las oscilaciones se vuelven violentas y, por tanto, las derivadas aumentan o disminuyen drásticamente.