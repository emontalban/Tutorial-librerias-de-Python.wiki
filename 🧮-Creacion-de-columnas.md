![Ilustración decorativa de tablas y datos](assets/images/Creacion-de-columnas-panda.png)

---

Vamos a calcular cuánto se cobra por cada registro: unidades multiplicadas por precio unitario. Ese importe no es un beneficio, porque no conocemos los costes.

## 1. Código completo

```python
import pandas as pd

ventas = pd.read_csv("ventas_supermercado.csv")
ventas["importe"] = (
    ventas["cantidad"] * ventas["precio_unitario"]
).round(2)
ventas["fecha"] = pd.to_datetime(ventas["fecha"], format="%Y-%m-%d")
ventas["dia"] = ventas["fecha"].dt.day
print(ventas.head().to_string(index=False))
```

Ejecuta este bloque en `analisis.py` con `python analisis.py`.

## 2. Multiplicar columnas

`read_csv()` lee el CSV. `ventas["cantidad"] * ventas["precio_unitario"]` multiplica los valores de ambas columnas fila por fila. Para dos unidades a 1,15 €, obtenemos 2,30 €.

`round(2)` redondea cada resultado a dos decimales. `ventas["importe"] =` crea la columna o la reemplaza si ya existe. Los paréntesis permiten repartir el cálculo en varias líneas.

Los números decimales de Python pueden tener pequeñas aproximaciones internas. Redondear sirve para este ejercicio; no convierte los valores en un sistema contable de precisión exacta. Mostrar `2.3` en vez de `2.30` tampoco cambia su valor.

## 3. Extraer el día

`pd.to_datetime()` convierte texto a fechas. `format="%Y-%m-%d"` exige año, mes y día separados por guiones. Una fecha no válida provoca un error para que podamos revisarla.

`.dt` da acceso a las partes de una columna de fechas. `.day` obtiene el día del mes; es un atributo, por eso no lleva paréntesis. `ventas["dia"] =` guarda esos días en una columna nueva.

`head()` selecciona cinco filas; `to_string(index=False)` las convierte a texto sin índice y `print()` las muestra.

## Practica

1. Comprueba a mano el importe de la primera fila.
2. Crea `mes` usando `.dt.month`, atributo que obtiene el número del mes.
3. Filtra las filas cuyo `importe` sea mayor que 10.

---

[ ⬅️ 🔍  Selección y filtrado](🔍-Seleccion-y-filtrado) | [📊 Análisis de las ventas ➡️](📊-Analisis-de-las-ventas)
