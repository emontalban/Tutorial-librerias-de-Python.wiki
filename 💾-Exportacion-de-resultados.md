
![Ilustración decorativa de tablas y datos](assets/images/Exportacion-de-resultados-panda.png)

---

Las variables desaparecen al cerrar el programa. Exportar permite conservar una tabla en un archivo.

## 1. Código completo

```python
import pandas as pd

ventas = pd.read_csv("ventas_supermercado.csv")
ventas["importe"] = (ventas["cantidad"] * ventas["precio_unitario"]).round(2)
resumen = ventas.groupby("categoria", as_index=False)["importe"].sum()
resumen.to_csv("resumen_categorias.csv", index=False, encoding="utf-8")
comprobacion = pd.read_csv("resumen_categorias.csv")
print(comprobacion.to_string(index=False))
```

Ejecuta `python analisis.py` desde la carpeta del proyecto.

## 2. Entender cada operación

`read_csv()` carga una tabla. La multiplicación calcula los importes y `round(2)` los redondea. `groupby()` reúne las categorías y `sum()` suma el importe de cada una, como en el capítulo anterior.

`to_csv()` escribe una tabla en disco:

| Argumento | Función |
|---|---|
| `"resumen_categorias.csv"` | Nombre del archivo de destino, en la carpeta desde la que ejecutamos el comando. |
| `index=False` | Evita guardar el índice como una columna adicional. |
| `encoding="utf-8"` | Usa una codificación compatible con tildes y otros caracteres. |

Si el archivo ya existe, esta llamada lo sobrescribe. Elige otro nombre para conservar una exportación anterior. El CSV guarda valores, no colores ni formatos de una hoja de cálculo.

Volvemos a leer el archivo para comprobarlo. `to_string(index=False)` prepara el texto y `print()` muestra el resultado.

## 3. Separadores alternativos

Algunas configuraciones de hojas de cálculo esperan punto y coma entre columnas y coma decimal:

```python
resumen.to_csv("resumen_excel.csv", index=False, sep=";", decimal=",", encoding="utf-8-sig")
```

`sep` define el separador entre campos, `decimal` el separador decimal y `utf-8-sig` añade una marca de codificación que algunas aplicaciones reconocen. Para volver a leer este archivo utiliza `pd.read_csv("resumen_excel.csv", sep=";", decimal=",")` con los mismos separadores.

## Practica

Exporta el resumen por método de pago y vuelve a leerlo. Comprueba que no aparece una columna adicional llamada `Unnamed: 0`; suele indicar que se guardó un índice.

Referencia: [exportación CSV en Pandas](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.to_csv.html).

---

[ ⬅️ 📊 Análisis](📊-Analisis-de-las-ventas) | [📑 Matplotlib ➡️](📑-Graficos-con-Matplotlib)
