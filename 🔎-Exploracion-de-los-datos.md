
![Exploración de los datos: Conocer la tabla antes de analizarla](assets/images/Exploracion-de-los-datos.svg)

Antes de modificar una tabla, necesitamos conocer su estructura: cuántas filas tiene, qué columnas contiene y qué tipos de datos utiliza.

## 1. Cargar los datos

En nuestro archivo `analisis.py`, partimos de este código:

```python
import pandas as pd

df = pd.read_csv("ventas_supermercado.csv")
```

Los ejemplos siguientes se añaden después de estas líneas.

## 2. Consultar el tamaño: shape

`shape` indica cuántas filas y columnas tiene la tabla.

```python
print(df.shape)
```

Resultado:

```text
(50, 6)
```

Esto significa que hay **50 filas y 6 columnas**. La línea de encabezados del CSV no cuenta como una fila de datos.

Podemos consultar cada cantidad por separado:

```python
print("Número de filas:", df.shape[0])
print("Número de columnas:", df.shape[1])
```

- `[0]` obtiene la primera posición: las filas.
- `[1]` obtiene la segunda posición: las columnas.

`shape` es un atributo: se utiliza sin paréntesis.

## 3. Consultar los nombres de las columnas: columns

`columns` muestra los nombres de las columnas.

```python
print(df.columns)
```

Para mostrarlos como una lista de Python:

```python
print(df.columns.tolist())
```

`tolist()` convierte los nombres de las columnas en una lista de Python, una colección ordenada de valores entre corchetes.

Resultado:

```text
['fecha', 'producto', 'categoria', 'cantidad', 'precio_unitario', 'metodo_pago']
```

Debemos respetar estos nombres al seleccionar columnas: las mayúsculas, los espacios y los guiones bajos cuentan.

## 4. Consultar los tipos de datos: dtypes

`dtypes` muestra el tipo de datos de cada columna.

```python
print(df.dtypes)
```

En nuestro archivo encontraremos:

| Columna | Tipo esperado al leer el CSV | Qué significa |
|---|---|---|
| `fecha` | Texto | Todavía no se ha convertido a fecha. |
| `producto` | Texto | Contiene nombres de productos. |
| `categoria` | Texto | Contiene nombres de categorías. |
| `cantidad` | `int64` | Contiene números enteros. |
| `precio_unitario` | `float64` | Contiene números decimales. |
| `metodo_pago` | Texto | Contiene formas de pago. |

Las columnas de texto pueden aparecer como `str`, `string` u `object`, según la versión y la configuración de Pandas. `object` también puede contener otros tipos de valores.

Aunque `fecha` tenga valores como `2026-10-01`, `read_csv()` no la convierte automáticamente a un tipo de fecha con el código que hemos utilizado. Lo haremos en la limpieza.

![Ilustración decorativa de tablas y datos](assets/images/Exploracion-de-los-datos-panda.png)

## 5. Consultar un resumen general: info()

`info()` muestra las columnas, los valores no vacíos y los tipos de datos.

```python
df.info()
```

En su salida verás:

| Dato | Qué indica |
|---|---|
| `RangeIndex` | El número de filas y el rango del índice. |
| `Column` | El nombre de cada columna. |
| `Non-Null Count` | Cuántos valores no vacíos contiene cada columna. |
| `Dtype` | El tipo de datos de la columna. |
| `memory usage` | La memoria que utiliza la tabla. |

Si una columna tiene 50 valores no vacíos y la tabla tiene 50 filas, no faltan datos en esa columna.

Utilizamos `df.info()` directamente porque ya imprime su propio resumen. No hace falta escribir `print(df.info())`, que añadiría un `None` al final.

## 6. Resumir las columnas numéricas: describe()

`describe()` calcula estadísticas de las columnas numéricas.

```python
print(df.describe())
```

En nuestro CSV resumirá `cantidad` y `precio_unitario`.

| Resultado | Qué significa |
|---|---|
| `count` | Cantidad de valores no vacíos. |
| `mean` | Media de los valores. |
| `std` | Desviación estándar: indica cuánto varían los valores respecto a la media. |
| `min` | Valor mínimo. |
| `25%` | Primer cuartil: marca aproximadamente el primer cuarto de los datos ordenados. |
| `50%` | Mediana: valor central de los datos ordenados. |
| `75%` | Tercer cuartil: marca aproximadamente tres cuartos de los datos ordenados. |
| `max` | Valor máximo. |

Por ejemplo, `mean` en `precio_unitario` representa el precio unitario medio de los registros, no el importe medio de una venta.

## 7. Resumir una columna de texto

También podemos aplicar `describe()` a una columna concreta:

```python
print(df["producto"].describe())
```

Para el texto, el resumen cambia:

| Resultado | Qué significa |
|---|---|
| `count` | Cantidad de valores no vacíos. |
| `unique` | Cantidad de valores diferentes. |
| `top` | Valor que más se repite. |
| `freq` | Veces que aparece ese valor. |

Si varios productos empatan como los más frecuentes, `top` muestra uno de ellos.

Para incluir tanto columnas numéricas como de texto:

```python
print(df.describe(include="all"))
```

Pueden aparecer valores `NaN` en este resumen porque algunas estadísticas no se aplican a ciertos tipos de columnas. Por ejemplo, no se calcula una media de los nombres de productos. Eso no significa que falten datos en esas celdas del CSV.

## 8. Detectar valores vacíos: isna().sum()

Un valor vacío indica que falta información.

```python
print(df.isna().sum())
```

Esta expresión combina dos métodos:

1. `isna()` marca cada celda como `True` si está vacía y como `False` si tiene un valor.
2. `sum()` suma esas marcas por columna: cada `True` cuenta como uno.

En nuestro archivo, todas las columnas deberían mostrar `0`, porque lo hemos creado sin valores vacíos.

Un espacio o un texto como `"desconocido"` no se considera automáticamente un valor vacío.

## 9. Detectar filas duplicadas: duplicated().sum()

Para contar las filas completamente repetidas:

```python
print(df.duplicated().sum())
```

`duplicated()` marca las repeticiones posteriores a la primera aparición. `sum()` cuenta cuántas hay.

Una fila se considera duplicada aquí cuando coincide en las seis columnas con una fila anterior.

Que un producto aparezca varias veces no significa que la fila esté duplicada: puede haberse vendido en diferentes fechas o cantidades.

Además, dos ventas reales podrían coincidir en todos sus datos. Por eso debemos revisar las coincidencias antes de eliminarlas.

## 10. Código completo

```python
import pandas as pd

df = pd.read_csv("ventas_supermercado.csv")

print("TAMAÑO DE LA TABLA")
print(df.shape)

print("\n" + "-" * 50)

print("NOMBRES DE LAS COLUMNAS")
print(df.columns.tolist())

print("\n" + "-" * 50)

print("TIPOS DE DATOS")
print(df.dtypes)

print("\n" + "-" * 50)

print("INFORMACIÓN GENERAL")
df.info()

print("\n" + "-" * 50)

print("RESUMEN NUMÉRICO")
print(df.describe())

print("\n" + "-" * 50)

print("RESUMEN DE PRODUCTOS")
print(df["producto"].describe())

print("\n" + "-" * 50)

print("VALORES VACÍOS POR COLUMNA")
print(df.isna().sum())

print("\n" + "-" * 50)

print("FILAS DUPLICADAS")
print(df.duplicated().sum())
```

## Practica

Ejecuta el código y responde:

1. ¿Cuántas filas y columnas tiene la tabla?
2. ¿Qué tipo de datos tiene `cantidad`?
3. ¿Cuál es la cantidad máxima vendida en un registro?
4. ¿Cuál es el precio unitario mínimo?
5. ¿Cuántos productos diferentes hay?
6. ¿Falta algún valor en las columnas?

---

[⬅️ Carga del archivo CSV](Carga-del-archivo-CSV) | [Limpieza de los datos ➡️](limpieza_de_Datos)
