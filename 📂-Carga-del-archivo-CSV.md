![Ilustración decorativa de tablas y datos](assets/images/Carga-del-archivo-CSV-panda.svg)

---

Vamos a leer el archivo de ventas con Pandas y aprender distintas formas de mostrar sus registros.

## 1. ¿Qué es un archivo CSV?

Un CSV es un archivo de texto que guarda datos en forma de tabla.

En nuestro archivo:
- La primera línea contiene los nombres de las columnas.
- Cada línea siguiente contiene un registro de venta.
- Las comas separan los valores de las columnas.

Estas son las primeras líneas:

```csv
fecha,producto,categoria,cantidad,precio_unitario,metodo_pago
2026-10-01,Leche,Lacteos,2,1.15,Efectivo
2026-10-01,Yogur,Lacteos,5,1.80,Efectivo
```

Los precios utilizan el punto como separador decimal: `1.15` significa 1,15 euros.

## 2. Importar Pandas

Abre `analisis.py` y escribe:

```python
import pandas as pd
```

Esta instrucción carga Pandas y le asigna el nombre corto `pd`.

## 3. Leer el archivo

Añade esta línea:

```python
df = pd.read_csv("ventas_supermercado.csv")
```

| Parte | Qué hace |
|---|---|
| `pd` | Es el nombre que hemos dado a Pandas. |
| `read_csv()` | Es la función que lee un archivo CSV. |
| `"ventas_supermercado.csv"` | Es el nombre del archivo que queremos leer. |
| `df =` | Guarda la tabla resultante en una variable llamada `df`. |

La tabla que crea Pandas se llama **DataFrame**: organiza los datos en filas y columnas.

`df` es un nombre habitual para esta variable, pero podríamos llamarla `ventas`.

## 4. Mostrar las primeras filas: head()

`head()` selecciona las primeras cinco filas de la tabla.

```python
print(df.head())
```

Si queremos ver otra cantidad, la indicamos dentro de los paréntesis:

```python
# Mostramos las primeras tres filas.
print(df.head(3))
```

`head()` selecciona las filas y `print()` las muestra en la terminal.

## 5. Mostrar las últimas filas: tail()

`tail()` selecciona las últimas cinco filas de la tabla.

```python
print(df.tail())
```

También podemos indicar cuántas queremos:

```python
# Mostramos las últimas tres filas.
print(df.tail(3))
```

Es útil para comprobar los registros del final del archivo.

## 6. Mostrar la tabla completa: to_string()

Si escribimos:

```python
print(df)
```

Pandas puede abreviar la salida y mostrar puntos suspensivos (`...`) cuando hay muchas filas o columnas.

Para mostrar todas las filas y columnas de nuestra tabla, usamos:

```python
print(df.to_string())
```

`to_string()` convierte la tabla en texto para mostrarla. No modifica los datos de `df`.

También podemos ocultar el índice al imprimir:

```python
print(df.to_string(index=False))
```

`index=False` oculta los números que aparecen a la izquierda de las filas. No elimina ninguna columna ni modifica la tabla.

Podemos combinar estos métodos:

```python
# Mostramos las primeras diez filas con todas sus columnas,
# sin el índice.
print(df.head(10).to_string(index=False))
```

Primero `head(10)` selecciona diez filas y después `to_string()` las convierte en texto.

## 7. Resumen de los métodos

| Código | Qué muestra |
|---|---|
| `df.head()` | Las primeras cinco filas. |
| `df.head(3)` | Las primeras tres filas. |
| `df.tail()` | Las últimas cinco filas. |
| `df.tail(3)` | Las últimas tres filas. |
| `df.to_string()` | Todas las filas y columnas como texto. |
| `df.to_string(index=False)` | La tabla completa como texto, sin mostrar el índice. |

Para ver estos resultados en la terminal, colocamos cada expresión dentro de `print()`.

---

![Ilustración decorativa de tablas y datos](assets/images/Carga-del-archivo-CSV-panda.png)

---

## 8. Código completo

Tu archivo `analisis.py` debe quedar así:

```python
import pandas as pd

# Leemos el CSV y guardamos la tabla en df.
df = pd.read_csv("ventas_supermercado.csv")

print("PRIMERAS CINCO FILAS")
print(df.head())

print("\n" + "-" * 50)

print("ÚLTIMAS CINCO FILAS")
print(df.tail())

print("\n" + "-" * 50)

print("TABLA COMPLETA SIN ÍNDICE")
print(df.to_string(index=False))
```

En las líneas de separación:

- `"\n"` añade un salto de línea.
- `"-" * 50` repite el guion cincuenta veces.
- `+` une ambos textos.

Guarda los cambios y ejecuta:

```powershell
python analisis.py
```

Ejecuta el comando desde la carpeta que contiene `analisis.py` y `ventas_supermercado.csv`.

## 9. Entender el índice

A la izquierda de la tabla verás números como `0`, `1`, `2`, `3` y `4`.

Son el **índice** que Pandas ha asignado a las filas. En este caso empieza en cero y no forma parte de las seis columnas del CSV.

Al utilizar `tail()`, verás los índices de las últimas filas: no vuelven a empezar en cero.

## Practica

1. Muestra las primeras ocho filas.
2. Muestra las últimas cuatro filas.
3. Muestra toda la tabla sin el índice.
4. Muestra las primeras diez filas sin el índice.

---

[⬅️ Preparación del proyecto](Preparacion-del-proyecto) | [Exploración de los datos ➡️](Exploracion-de-los-datos)