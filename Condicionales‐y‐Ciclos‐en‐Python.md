# Condicionales en Python y ciclo while en Python
## El bucle while
Un bucle while permite repetir la ejecución de un grupo de instrucciones mientras se cumpla una condición (es decir, mientras la condición tenga el valor True).
La sintaxis del bucle while es la siguiente:

![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/ciclowhile1.png)

La ejecución de esta estructura de control while es la siguiente:
* Python evalúa la condición:
1. Si el resultado es **True** se ejecuta el cuerpo del bucle. Una vez ejecutado el cuerpo del bucle, se repite el proceso (se evalúa de nuevo la condición y, si es cierta, se ejecuta de nuevo el cuerpo del bucle) una y otra vez mientras la condición sea cierta.
2. Si el resultado es **False**, el cuerpo del bucle no se ejecuta y continúa la ejecución del resto del programa.

Por ejemplo, el siguiente programa escribe los números del 1 al 3:
![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/ejemplowhile.png)
### Bucles infinitos
Si la condición del bucle se cumple siempre, el bucle no terminará nunca de ejecutarse y tendremos lo que se denomina un bucle infinito. Aunque a veces es necesario utilizar bucles infinitos en un programa, normalmente se deben a errores que se deben corregir.
![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/bucleinfinito.png)

## If  Elif  Else 
### La sintaxis de la construcción if es la siguiente:
![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/IF.png)

La ejecución de esta construcción es la siguiente:
* La condición se evalúa siempre.
 * Si el resultado es **True** se ejecuta el bloque de sentencias
 * Si el resultado es **False** no se ejecuta el bloque de sentencias.
Ejemplo de if:
![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/EJEMPLOIF.png)
### La sintaxis de la construcción if..else es la siguiente:
![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/ifelse.png)

La ejecución de esta construcción es la siguiente:
* La condición se evalúa siempre.
 * Si el resultado es **True** se ejecuta solamente el bloque de sentencias 1
 * Si el resultado es **False** se ejecuta solamente el bloque de sentencias 2.
Ejemplo de if ... else:
![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/ejemploifelse.png)
### Sintaxis de la sentencia condicional if ... elif ... else es la siguiente:
![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/ifelifelse.png)
* Si se cumple la condición 1, se ejecuta el bloque 1
* Si no se cumple la condición 1 pero sí que se cumple la condición 2, se ejecuta el bloque 2
* Si no se cumplen ni la condición 1 ni la condición 2, se ejecuta el bloque 3.
Ejemplo de if ...elif ... else:
![](https://github.com/Into-Programacion-P-Oct23-Feb24/consulta-1bim-Kevinme789/blob/main/ejemploifelifelse.png)

## Bibliografia: 
https://www.mclibre.org/consultar/python/lecciones/python-while.html

https://www.mclibre.org/consultar/python/lecciones/python-if-else.html