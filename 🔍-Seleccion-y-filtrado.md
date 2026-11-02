
![Ilustración decorativa de tablas y datos](assets/images/Seleccion-y-filtrado-panda.png)

---

Seleccionar columnas permite decidir qué información mostramos. Filtrar permite elegir filas según una condición.

## 1. Punto de partida

Cada capítulo incluye un ejemplo completo: sustituye el contenido de `analisis.py` por el bloque del capítulo y ejecuta `python analisis.py`. No hace falta conservar variables de una ejecución anterior.

```python
import pandas as pd

ventas = pd.read_csv("ventas_supermercado.csv")
productos = ventas["producto"]
detalle = ventas[["producto", "cantidad"]]
lacteos = ventas[ventas["categoria"] == "Lacteos"]
seleccion = ventas[
    (ventas["categoria"] == "Lacteos") & (ventas["cantidad"] >= 3)
]
print(detalle.head())
print(seleccion.to_string(index=False))
```

`read_csv()` carga la tabla. Una variable guarda un resultado mediante `=`. Las comillas delimitan texto y los corchetes seleccionan datos.

## 2. Una columna o varias

`ventas["producto"]` devuelve una **Series**, una columna con su índice. `ventas[["producto", "cantidad"]]` devuelve un **DataFrame**, una tabla con dos columnas. Los corchetes interiores forman una lista de nombres; los exteriores seleccionan esa lista en la tabla.

`head()` devuelve las primeras cinco filas. `print()` muestra su argumento en la terminal.

## 3. Condiciones

`ventas["categoria"] == "Lacteos"` compara cada celda con el texto y devuelve una serie de valores `True` o `False`. Al colocarla dentro de `ventas[...]`, conservamos solo las filas marcadas como `True`. `==` compara; `=` asigna una variable.

| Operador | Significado |
|---|---|
| `==`, `!=` | Igual, distinto. |
| `>`, `>=` | Mayor, mayor o igual. |
| `<`, `<=` | Menor, menor o igual. |
| `&` | Se cumplen ambas condiciones. |
| `\|` | Se cumple al menos una condición. |

Cada condición combinada debe ir entre paréntesis. En estas comparaciones de columnas usamos `&` y `|`; `and` y `or` no realizan esta operación fila por fila.

`to_string(index=False)` convierte la tabla a texto y oculta el índice al mostrarla. Filtrar no borra las filas de `ventas`. Una selección sin coincidencias devuelve una tabla vacía.

## Practica

1. Selecciona solo `producto` y `precio_unitario`.
2. Muestra las ventas pagadas con tarjeta (el texto es `Tarjeta`).
3. Filtra las ventas de tres o más unidades pagadas con tarjeta.

Comprueba el último ejercicio usando `(ventas["cantidad"] >= 3) & (ventas["metodo_pago"] == "Tarjeta")`.

---

[🧹 ⬅️ Limpieza](🧹-limpieza_de_Datos) | [🧮 Creación de columnas ➡️](🧮-Creacion-de-columnas)
