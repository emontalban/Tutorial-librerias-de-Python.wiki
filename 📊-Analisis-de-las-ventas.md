
![Ilustración decorativa de tablas y datos](assets/images/Analisis-de-las-ventas-panda.png)

---

Una pregunta concreta guía el análisis: ¿qué categoría acumula más importe vendido?

## 1. Código completo

```python
import pandas as pd

ventas = pd.read_csv("ventas_supermercado.csv")
ventas["importe"] = (ventas["cantidad"] * ventas["precio_unitario"]).round(2)
resumen = ventas.groupby("categoria", as_index=False)["importe"].sum()
resumen = resumen.sort_values("importe", ascending=False)
print(resumen.to_string(index=False))
print("Importe total:", ventas["importe"].sum())
print("Importe medio por registro:", ventas["importe"].mean())
```

Sustituye el contenido de `analisis.py` y ejecuta `python analisis.py`.

## 2. Agrupar y sumar

`read_csv()` lee las ventas y `round(2)` redondea el importe calculado por fila.

`groupby("categoria", as_index=False)` reúne los registros de la misma categoría. Todavía no calcula un total. `as_index=False` mantiene `categoria` como columna en la tabla final.

`["importe"]` elige la columna que vamos a resumir. `sum()` suma los importes dentro de cada grupo. El resultado tiene una fila por categoría. No estamos contando ventas: estamos sumando euros.

## 3. Ordenar y calcular una media

`sort_values("importe", ascending=False)` devuelve las filas ordenadas por importe de mayor a menor. `ascending=True` las ordenaría de menor a mayor. Asignamos el resultado de nuevo a `resumen` porque esta llamada no modifica la tabla original.

`ventas["importe"].sum()` suma toda la columna, sin agrupar. `mean()` calcula su media: suma los importes y los divide por la cantidad de valores no vacíos.

La media corresponde a un **registro de producto vendido**, no a un ticket completo: el archivo no contiene identificadores de tickets.

`to_string(index=False)` prepara el resumen como texto sin índice; `print()` lo muestra junto a los mensajes indicados.

## Practica

1. Agrupa por `metodo_pago` en lugar de `categoria`.
2. Ordena los totales de menor a mayor.
3. Comprueba que la suma de `resumen["importe"]` coincide con la suma de `ventas["importe"]` (puede haber pequeñas diferencias de representación decimal).

Referencia: [agrupaciones en Pandas](https://pandas.pydata.org/docs/user_guide/groupby.html).

---

[⬅️ 🧮  Creación de columnas](🧮-Creacion-de-columnas) | [💾 Exportación ➡️](💾-Exportacion-de-resultados)
