# Modelo de Regresión: Predicción de la UF (Unidad de Fomento)

Este Notebook tiene por objetivo predecir el valor de la Unidad de Fomento en los próximos 3 semestre, implementado el modelo de la **Regresión Múltiple**.
Este modelo recoge una muestra de la data para usarlo de entrenamiento, con el fin de comprender como podría comportarse los valores. 

El código genera 3 modelos de Regresión Múltiple bajo las siguientes formulas:

$Y = M \cdot X + B$ (1er Grado)

$Y = A X^2 + B X + C$ (2do Grado)

$Y = A X^3 + B X^2 + C X + D$ (3er Grado)    

La función se curva a medida que tenga más coeficientes la expresion matematica. Con esto, se obtiene los resultados plasmados en un gráfico, 
ver que la función se adapte a los datos y obtener el valor que adquiere la UF en las siguientes fechas del 2027 (próximo año):

- 1 de Enero
- 1 de Junio
- 1 de Diciembre

Los valores utilizados en este modelo son extraídos del sitio web de Sistema de Impuestos Internos [Valor UF](https://www.sii.cl/valores_y_fechas/uf/uf2026.htm) y
dichos valores contempla desde 2016 hasta 2026 con ultimo valor obtenido en el día 10 de Agosto.

## Instrucciones


Para ejecutar correctamente el Notebook es necesario tener instalados las librerías, para ello, tiene que ejecutar el siguiente código en una consola de comandos: 

```pip install requirements.txt```
