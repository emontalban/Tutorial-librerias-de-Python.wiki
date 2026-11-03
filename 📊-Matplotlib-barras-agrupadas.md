![Gráfico de barras agrupadas](assets/images/Barras-agrupadas.png)

---

## 1. Qué es y cuándo utilizarlo

Coloca varias barras una al lado de otra para comparar grupos dentro de una misma categoría.

Los datos del ejemplo están incluidos en el código. Puedes ejecutarlo directamente con Matplotlib.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Si todavía no tienes Matplotlib, abre la terminal y ejecuta:

```bash
python -m pip install matplotlib
```

Copia el siguiente código en un archivo llamado `Matplotlib-barras-agrupadas.py`.

```python
import matplotlib.pyplot as plt

# Datos del gráfico.
posiciones = [0, 1, 2]
productos = ["Leche", "Pan", "Fruta"]
lunes = [12, 8, 15]
martes = [10, 11, 13]

# Creamos la figura y la zona de dibujo.
fig, ax = plt.subplots(figsize=(7, 4.5))

# Dibujamos las barras del lunes a la izquierda y las del martes a la derecha.
barras_lunes = ax.bar(
    [x - 0.2 for x in posiciones],
    lunes,
    width=0.4,
    label="Lunes",
    color="#25B4B5"
)
barras_martes = ax.bar(
    [x + 0.2 for x in posiciones],
    martes,
    width=0.4,
    label="Martes",
    color="#F4B83F"
)

# Ponemos los números encima de las barras.
ax.bar_label(barras_lunes, padding=4)
ax.bar_label(barras_martes, padding=4)

# Etiquetamos los ejes y dejamos espacio para los números y la leyenda.
ax.set_xticks(posiciones, productos)
ax.set_ylabel("Unidades")
ax.set_ylim(0, 19)
ax.legend(loc="upper left")
ax.set_title("Gráfico de barras agrupadas")

# Ajustamos los márgenes, guardamos y mostramos el gráfico.
fig.tight_layout()
fig.savefig("Matplotlib-barras-agrupadas.png", dpi=140)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecuta este comando en la terminal, desde la carpeta donde lo has guardado:

```bash
python Matplotlib-barras-agrupadas.py
```

El programa guarda `Matplotlib-barras-agrupadas.png` en esa carpeta. Si ya hay una imagen con ese nombre, la sustituye.

## 3. Resultado y cómo leerlo

![Gráfico de barras agrupadas: resultado del ejemplo](assets/graficos/Matplotlib-barras-agrupadas.png)

Busca **Pan** en el eje horizontal. La barra turquesa de la izquierda representa las **8 unidades del lunes** y la dorada de la derecha, las **11 del martes**. El martes se registraron 3 unidades más. Ambas barras parten de cero y puedes leer sus valores encima de ellas.

Usa barras agrupadas para comparar los días de cada producto. Si te interesa ver el total de ambos días y cuánto aporta cada uno, puedes usar barras apiladas.

## 4. Cómo funciona el código

### 4.1. Relacionar los productos con sus cantidades

`productos` contiene los nombres que aparecerán en el eje horizontal. Las listas `lunes` y `martes` contienen las cantidades en ese mismo orden. Por ejemplo, **Pan** ocupa la segunda posición en `productos`, así que le corresponden el segundo número de `lunes` (8) y el segundo de `martes` (11).

`posiciones = [0, 1, 2]` indica dónde está el centro de cada pareja de barras. El centro de Leche está en 0, el de Pan en 1 y el de Fruta en 2.

### 4.2. Colocar las barras una al lado de la otra

`plt.subplots(figsize=(7, 4.5))` crea `fig`, la figura completa, y `ax`, la zona donde dibujamos. El tamaño es de 7 pulgadas de ancho por 4,5 de alto.

Cada llamada a `ax.bar()` dibuja las barras de un día. Para que las dos barras de cada producto queden juntas, desplazamos sus centros a lados opuestos.

| Expresión | Qué hace | Ejemplo con Pan, cuyo centro es 1 |
|---|---|---|
| `[x - 0.2 for x in posiciones]` | Recorre las posiciones y resta 0,2 a cada una. Coloca las barras del lunes a la izquierda. | Centro en 0,8 |
| `[x + 0.2 for x in posiciones]` | Recorre las posiciones y suma 0,2 a cada una. Coloca las barras del martes a la derecha. | Centro en 1,2 |
| `width=0.4` | Da a cada barra un ancho de 0,4. La mitad del ancho queda a cada lado de su centro. | Las dos barras se tocan en 1. |

`ax.set_xticks(posiciones, productos)` escribe cada nombre justo debajo del centro de su pareja. Si dibujas ambos días con las mismas posiciones, las barras se superponen.

### 4.3. Elegir los colores, añadir los números y mostrar la leyenda

| Parte del código | Qué hace |
|---|---|
| `color="#25B4B5"` y `color="#F4B83F"` | Pintan las barras del lunes en turquesa y las del martes en dorado. |
| `barras_lunes` y `barras_martes` | Guardan las barras que devuelve cada llamada a `ax.bar()` para poder añadirles etiquetas después. |
| `ax.bar_label(barras_lunes, padding=4)` | Escribe la altura encima de cada barra del lunes y deja 4 puntos de separación. La segunda llamada hace lo mismo para el martes. |
| `label="Lunes"` y `label="Martes"` | Dan nombre a cada serie. `ax.legend(loc="upper left")` muestra esos nombres y sus colores en la esquina superior izquierda. |
| `ax.set_ylim(0, 19)` | Fija el eje vertical de 0 a 19. Deja espacio encima de la barra más alta, que mide 15. |

`ax.set_ylabel("Unidades")` indica qué mide el eje vertical y `ax.set_title()` añade el título del gráfico.

### 4.4. Guardar y mostrar la figura

`fig.tight_layout()` ajusta los márgenes para que quepan los textos. `fig.savefig()` guarda el PNG a 140 puntos por pulgada. Después, `plt.show()` abre el gráfico y `plt.close(fig)` libera los recursos de la figura cuando el programa continúa. Si no aparece una ventana, puedes abrir el PNG guardado.

## 5. Practica y comprueba

Cambia el nombre Lunes por Semana 1 en la leyenda.

<details>
<summary>Ver solución</summary>

Dentro de la llamada `barras_lunes = ax.bar(...)`, sustituye solo esta línea.

```python
    label="Semana 1",
```

Al ejecutar el programa, la leyenda mostrará **Semana 1** en lugar de **Lunes**. Las etiquetas sobre las barras turquesas seguirán siendo **12, 8 y 15**, porque esos valores vienen de la lista `lunes`.

![Solución: Gráfico de barras agrupadas](assets/graficos/Matplotlib-barras-agrupadas-solucion.png)

</details>

--- 

Referencia: [documentación oficial](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.bar.html).

---

[⬅️ 📊  Gráfico de barras horizontales](📊-Matplotlib-barras-horizontales) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📊 Gráfico de barras apiladas ➡️](📊-Matplotlib-barras-apiladas)

