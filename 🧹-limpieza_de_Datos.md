# 🧹 Limpieza de los datos

![Un panda limpia una tabla de datos](assets/images/limpieza_de_datos.png)

---

Limpiar los datos consiste en revisar y corregir problemas que podrían dificultar el análisis: valores vacíos, formatos incorrectos o espacios innecesarios.

Nuestro CSV se ha creado sin valores vacíos y con los números preparados. Aun así, practicaremos las comprobaciones y convertiremos la columna `fecha`.


## 1. Cargar los datos y crear una copia

```python
import pandas as pd

df = pd.read_csv("ventas_supermercado.csv")

# Creamos una copia para preparar los datos.
ventas = df.copy()
```

Trabajaremos con `ventas`. Así conservamos en `df` los datos tal como se cargaron.

`copy()` crea una copia de la tabla. Al asignarla a `ventas`, podemos preparar esa copia y conservar `df` para comparar los resultados.

## 2. Comprobar si faltan valores

```python
print(ventas.isna().sum())
```

- `isna()` detecta las celdas vacías.
- `sum()` cuenta cuántas hay en cada columna.

En nuestro archivo, el resultado debería ser cero en todas las columnas.

### ¿Qué haríamos si faltaran datos?

La decisión depende de la columna y del significado del dato.

Por ejemplo, si desconocemos el método de pago, podríamos indicarlo así:

```python
ventas["metodo_pago"] = ventas["metodo_pago"].fillna("Desconocido")
```

`fillna()` sustituye los valores vacíos por el valor indicado.

En nuestro archivo esta instrucción no cambiará nada porque no faltan métodos de pago.

**No debemos sustituir automáticamente una cantidad o un precio vacío por cero:** no conocer un valor no significa que sea cero.

## 3. Revisar las filas repetidas

Para contar las filas completamente repetidas:

```python
print(ventas.duplicated().sum())
```

Para mostrarlas, incluyendo todas las apariciones de cada coincidencia:

```python
print(ventas[ventas.duplicated(keep=False)])
```

`keep=False` permite ver todas las filas que coinciden, incluida la primera.

**Un producto puede aparecer muchas veces porque se ha vendido en distintas ocasiones. Eso no es un error.**

Incluso dos filas iguales podrían representar ventas reales diferentes. Por eso no eliminaremos coincidencias sin comprobar su origen.

Si confirmamos que una fila se ha registrado dos veces por error, podemos eliminar las repeticiones con:

```python
# Ejemplo: ejecutar solo si hemos confirmado el error.
ventas = ventas.drop_duplicates()
```

`drop_duplicates()` conserva la primera aparición y elimina las siguientes filas idénticas.

## 4. Eliminar espacios al principio y al final

En otros archivos podríamos encontrar textos como:

```text
"Leche"
" Leche "
```

Aunque parezcan el mismo nombre, los espacios hacen que sean distintos.

Podemos eliminarlos con `.str.strip()`:

```python
ventas["producto"] = ventas["producto"].str.strip()
ventas["categoria"] = ventas["categoria"].str.strip()
ventas["metodo_pago"] = ventas["metodo_pago"].str.strip()
```

Veamos una línea por partes:

```python
ventas["producto"] = ventas["producto"].str.strip()
```

| Parte | Qué hace |
|---|---|
| `ventas["producto"]` a la derecha | Selecciona la columna que queremos limpiar. |
| `.str` | Permite aplicar operaciones de texto a la columna. |
| `.strip()` | Quita los espacios del principio y del final de cada texto. |
| `ventas["producto"] =` | Guarda el resultado en esa misma columna. |

`strip()` no elimina los espacios que hay entre palabras.

## 5. Convertir la columna fecha

Actualmente, `fecha` contiene texto como `"2026-10-01"`.

Para trabajar con días, meses o años, la convertimos a un tipo de fecha:

```python
ventas["fecha"] = pd.to_datetime(
    ventas["fecha"],
    format="%Y-%m-%d"
)
```

`pd.to_datetime()` convierte los textos en fechas.

El parámetro `format` indica cómo están escritos los valores:

| Código | Significado | Ejemplo |
|---|---|---|
| `%Y` | Año de cuatro cifras. | `2026` |
| `%m` | Mes de dos cifras. | `10` |
| `%d` | Día de dos cifras. | `01` |

Los guiones indican los separadores que aparecen en el texto.

Comprobamos el resultado:

```python
print(ventas.dtypes)
```

La columna `fecha` debería aparecer con un tipo que empieza por `datetime64`.

## 6. Revisar cantidades y precios

Las cantidades y los precios de nuestro archivo deben ser mayores que cero.

Podemos buscar registros que incumplan esa condición:

```python
print("REGISTROS CON CANTIDAD CERO O NEGATIVA")
print(ventas[ventas["cantidad"] <= 0])

print("REGISTROS CON PRECIO CERO O NEGATIVO")
print(ventas[ventas["precio_unitario"] <= 0])
```

Por ejemplo:

```python
ventas["cantidad"] <= 0
```

Comprueba, fila por fila, si la cantidad es menor o igual que cero.

Los corchetes exteriores seleccionan las filas que cumplen esa condición.

Si aparece `Empty DataFrame`, la búsqueda no ha encontrado registros con esa condición. No significa que nuestra tabla original esté vacía.

Estas reglas corresponden a nuestro ejercicio. En otros conjuntos de datos, una cantidad negativa podría representar una devolución.

## 7. Código completo

Este código prepara nuestra tabla sin eliminar registros:

```python
import pandas as pd

# Cargamos los datos originales.
df = pd.read_csv("ventas_supermercado.csv")

# Creamos una copia para trabajar.
ventas = df.copy()

# Comprobamos los valores vacíos.
print("VALORES VACÍOS")
print(ventas.isna().sum())

print("\n" + "-" * 50)

# Contamos las repeticiones posteriores a la primera aparición.
print("FILAS DUPLICADAS")
print(ventas.duplicated().sum())

# Quitamos espacios al principio y al final de los textos.
ventas["producto"] = ventas["producto"].str.strip()
ventas["categoria"] = ventas["categoria"].str.strip()
ventas["metodo_pago"] = ventas["metodo_pago"].str.strip()

# Convertimos los textos de fecha a un tipo de fecha.
ventas["fecha"] = pd.to_datetime(
    ventas["fecha"],
    format="%Y-%m-%d"
)

print("\n" + "-" * 50)

print("CANTIDADES CERO O NEGATIVAS")
print(ventas[ventas["cantidad"] <= 0])

print("\n" + "-" * 50)

print("PRECIOS CERO O NEGATIVOS")
print(ventas[ventas["precio_unitario"] <= 0])

print("\n" + "-" * 50)

print("TIPOS DE DATOS DESPUÉS DE LA PREPARACIÓN")
print(ventas.dtypes)

print("\n" + "-" * 50)

print("PRIMERAS CINCO FILAS")
print(ventas.head().to_string(index=False))
```

## Practica

1. Comprueba si falta algún método de pago.
2. Consulta el tipo de `fecha` antes y después de convertirla.
3. Comprueba si hay cantidades menores o iguales que cero.
4. Explica por qué no debemos eliminar una fila solo porque su producto aparece varias veces.

---

[🔎 ⬅️ Exploración de los datos](🔎-Exploracion-de-los-datos) | [🔍 Selección y filtrado ➡️](🔍-Seleccion-y-filtrado)
