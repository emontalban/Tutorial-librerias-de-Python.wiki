![Gráfico de barras apiladas](assets/images/Barras-apiladas.png)

---

## 1. Qué es y cuándo utilizarlo

Un **gráfico de barras apiladas** permite ver el **total de una categoría** y cómo se reparte entre distintas partes. En este ejemplo, cada producto (Leche, Pan y Fruta) tiene una barra formada por dos segmentos: unidades pagadas en efectivo y unidades pagadas con tarjeta.

A diferencia de las barras agrupadas, que aparecen una al lado de la otra, las barras apiladas colocan un segmento **encima del otro**. Es una buena opción cuando queremos comparar tanto los totales como su composición.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Si todavía no tienes Matplotlib, abre la terminal y ejecuta:

```bash
python -m pip install matplotlib
```

Copia el siguiente código en un archivo llamado `Matplotlib-barras-apiladas.py`.

```python
import matplotlib.pyplot as plt

# Datos del gráfico.
productos = ["Leche", "Pan", "Fruta"]
efectivo = [7, 3, 9]
tarjeta = [5, 5, 6]

# Creamos la figura y la zona de dibujo.
fig, ax = plt.subplots(figsize=(7, 4.5))
# Dibujamos el gráfico y etiquetamos sus ejes.
ax.bar(productos, efectivo, label="Efectivo")
ax.bar(productos, tarjeta, bottom=efectivo, label="Tarjeta")
ax.set_ylabel("Unidades")
ax.legend()
ax.set_title('Gráfico de barras apiladas')
# Ajustamos los márgenes, guardamos y mostramos el gráfico.
fig.tight_layout()
fig.savefig("Matplotlib-barras-apiladas.png", dpi=140)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecuta este comando en la terminal, desde la carpeta donde lo has guardado:

```bash
python Matplotlib-barras-apiladas.py
```

El programa guarda `Matplotlib-barras-apiladas.png` en esa carpeta. Si ya hay una imagen con ese nombre, la sustituye.

## 3. Resultado y cómo leerlo

![Gráfico de barras apiladas: resultado del ejemplo](assets/graficos/Matplotlib-barras-apiladas.png)

Leche suma 7 + 5 = 12 unidades. La parte superior de su barra está en 12, aunque el segmento de tarjeta mide 5.

En las agrupadas ambas series empiezan en cero. En las apiladas solo la inferior tiene esa base, por lo que comparar los segmentos superiores es más difícil.

## 4. Cómo funciona el código

### Los datos

`productos`, `efectivo`, `tarjeta` contienen los datos de este ejemplo. Las listas se escriben entre corchetes y sus elementos se separan con comas. Los textos van entre comillas y los números sin ellas.

Las listas que se representan juntas se emparejan por posición. En las listas de grupos, cada lista interior contiene las observaciones de un grupo; en una matriz, cada lista interior representa una fila.

### La figura y el gráfico

`import matplotlib.pyplot as plt` carga el módulo de dibujo con el nombre corto `plt`. `plt.subplots(figsize=(7, 4.5))` crea `fig`, la figura completa, y `ax`, la zona donde dibujamos. El tamaño se indica en pulgadas: primero el ancho y después el alto.

| Argumento | Qué hace |
|---|---|
| `efectivo / tarjeta` | Alturas de cada componente, no totales acumulados. |
| `bottom=efectivo` | Base de las barras de tarjeta: la altura de efectivo de cada producto. |
| `label` | Identifica cada componente en la leyenda. |

`legend()` muestra los nombres asignados con `label`. Los componentes deben compartir unidad y poder sumarse.

`set_title()` añade el título. Cuando aparecen, `set_xlabel()` y `set_ylabel()` ponen nombre a los ejes.

Si omites bottom, las dos series se superponen; no se apilan.

### Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para que quepan los textos. `fig.savefig()` guarda la imagen con una resolución de 140 puntos por pulgada. Guardamos antes de mostrarla para conservar el PNG al cerrar la ventana.

`plt.show()` muestra el gráfico y puede esperar hasta que cierres su ventana. `plt.close(fig)` libera los recursos de la figura cuando el programa continúa. En un entorno sin ventana gráfica, abre el PNG guardado para consultar el resultado.

## 5. Practica y comprueba

Cambia tarjeta a [2, 2, 2] y calcula los nuevos totales.

<details>
<summary>Ver solución</summary>

Sustituye la asignación de datos correspondiente, antes de dibujar el gráfico, por esta línea.

```python
tarjeta = [2, 2, 2]  # Totales: 9, 5 y 11.
```

Ejecuta otra vez el programa y compara el resultado con el original. Observa los ejes, las etiquetas y los valores, además del aspecto. Si solo cambia una opción visual, las cantidades representadas se mantienen.

![Solución: Gráfico de barras apiladas](assets/graficos/Matplotlib-barras-apiladas-solucion.png)

</details>

---

Referencia: [documentación oficial](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.bar.html).

---

[ ⬅️ 📊 Gráfico de barras agrupadas](📊-Matplotlib-barras-agrupadas) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📈 Gráfico de líneas ➡️](📈-Matplotlib-lineas)


