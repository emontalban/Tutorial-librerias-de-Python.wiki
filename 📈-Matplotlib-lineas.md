![Gráfico de líneas](assets/images/Grafico-de-lineas.png)

---

## 1. Qué es y cuándo utilizarlo

Un **gráfico de líneas** permite observar cómo cambia una cantidad a lo largo del tiempo o de otra secuencia ordenada. Cada punto representa una observación y los segmentos que los unen ayudan a identificar subidas, bajadas y tendencias.

En este ejemplo representamos las **unidades registradas durante cinco días**. Los datos ya están incluidos en el código: no necesitamos descargar ningún CSV.

Un gráfico de líneas es especialmente útil para seguir ventas por día, temperaturas a lo largo de la semana o visitas mensuales a una web. A diferencia de un gráfico de dispersión, **el orden de los puntos sí importa**.

## 2. Código completo

Si trabajas con un entorno virtual, actívalo. Si todavía no tienes Matplotlib, instala la biblioteca desde la terminal:

```bash
python -m pip install matplotlib
```

Crea un archivo llamado `Matplotlib-lineas.py` y copia este código:

```python
import matplotlib.pyplot as plt

# Datos: unidades registradas durante cinco días consecutivos.
dias = [1, 2, 3, 4, 5]
unidades = [8, 12, 10, 16, 14]

# Creamos la figura y el área donde dibujaremos el gráfico.
fig, ax = plt.subplots(figsize=(8, 4.8))

# Dibujamos la evolución con una línea discontinua y puntos circulares.
ax.plot(
    dias, unidades,
    color="#6554C0", linewidth=2.8, linestyle="--",
    marker="o", markersize=9,
    markerfacecolor="#FFB86B", markeredgecolor="#6554C0",
    markeredgewidth=1.8, label="Unidades por día"
)

# Añadimos el número registrado junto a cada punto.
for dia, cantidad in zip(dias, unidades):
    ax.annotate(str(cantidad), (dia, cantidad),
                xytext=(0, 11), textcoords="offset points",
                ha="center", fontsize=10, fontweight="bold")

# Personalizamos títulos, ejes y líneas de referencia.
ax.set_title("Evolución de unidades durante cinco días", fontsize=14, pad=16)
ax.set_xlabel("Día")
ax.set_ylabel("Unidades")
ax.set_xticks(dias)
ax.set_ylim(0, 20)
ax.set_yticks(range(0, 21, 4))
ax.grid(axis="y", linestyle=":", alpha=0.35)
ax.set_axisbelow(True)
ax.legend(loc="upper left")

# Guardamos la imagen y mostramos el gráfico.
fig.tight_layout()
fig.savefig("Matplotlib-lineas.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la terminal, en la carpeta donde esté guardado:

```bash
python Matplotlib-lineas.py
```

Se generará `Matplotlib-lineas.png` en esa misma carpeta. Si el archivo ya existe, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Gráfico de líneas: resultado del ejemplo](assets/graficos/Matplotlib-lineas.png)

- **Eje horizontal (X):** los días del 1 al 5.
- **Eje vertical (Y):** las unidades registradas.
- **Puntos:** cada círculo representa el valor exacto de un día; los números sobre ellos facilitan la lectura.
- **Línea discontinua:** conecta las observaciones en el orden de los días.
- **Cuadrícula horizontal:** ayuda a comparar los valores con la escala vertical.

El **día 1** se registran 8 unidades y el **día 2** aumentan a 12. El día 3 bajan a 10, el **día 4** alcanzan su máximo de **16** y el día 5 terminan en 14. En conjunto, del primer al último día hay un aumento de **6 unidades**.

**Importante:** la línea une medidas tomadas en días concretos; no demuestra qué ocurrió entre esas mediciones ni explica por qué cambiaron.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

```python
dias = [1, 2, 3, 4, 5]
unidades = [8, 12, 10, 16, 14]
```

Las dos listas tienen **cinco elementos** y se relacionan por su posición. El primer día tiene 8 unidades, el segundo 12 y así sucesivamente. Los valores de `dias` se sitúan en el eje X y los de `unidades` en el eje Y. Para representar una evolución temporal, conviene ordenar los días y mantener sus cantidades asociadas.

### 4.2. Crear la figura y dibujar la línea

`import matplotlib.pyplot as plt` importa la biblioteca con el nombre abreviado `plt`.

`fig, ax = plt.subplots(figsize=(8, 4.8))` crea la figura completa (`fig`) y el área del gráfico (`ax`). El tamaño se expresa en pulgadas: 8 de ancho y 4,8 de alto.

`ax.plot(dias, unidades, ...)` dibuja los puntos y los conecta. Los principales argumentos son:

| Argumento | Para qué sirve |
|---|---|
| `dias, unidades` | Indican las coordenadas X e Y de cada observación. |
| `color="#6554C0"` | Establece el color morado de la línea en formato hexadecimal. |
| `linewidth=2.8` | Ajusta el grosor de la línea. |
| `linestyle="--"` | Dibuja una línea discontinua; `"-"` la haría continua. |
| `marker="o"` | Coloca un marcador circular en cada dato; `"s"` crea cuadrados. |
| `markersize=9` | Define el tamaño de los marcadores. |
| `markerfacecolor="#FFB86B"` | Colorea de naranja suave el interior de cada marcador. |
| `markeredgecolor="#6554C0"` | Colorea de morado el borde de los marcadores. |
| `markeredgewidth=1.8` | Establece el grosor de ese borde. |
| `label="Unidades por día"` | Da nombre a la serie para mostrarlo en la leyenda. |

### 4.3. Mostrar los valores encima de los puntos

```python
for dia, cantidad in zip(dias, unidades):
    ax.annotate(str(cantidad), (dia, cantidad),
                xytext=(0, 11), textcoords="offset points",
                ha="center", fontsize=10, fontweight="bold")
```

`zip(dias, unidades)` empareja los elementos de ambas listas: `(1, 8)`, `(2, 12)`, etc. El bucle `for` recorre esas parejas.

`ax.annotate()` escribe cada cantidad junto a su punto. `str(cantidad)` convierte el número en texto; `(dia, cantidad)` señala el punto; `xytext=(0, 11)` desplaza la etiqueta **11 puntos hacia arriba** cuando usamos `textcoords="offset points"`. `ha="center"` centra el texto y `fontweight="bold"` lo pone en negrita.

### 4.4. Personalizar los ejes y el aspecto

| Instrucción | Qué hace |
|---|---|
| `ax.set_title(...)` | Añade un título al gráfico. `pad=16` separa el título del área de dibujo. |
| `ax.set_xlabel("Día")` | Nombra el eje horizontal. |
| `ax.set_ylabel("Unidades")` | Nombra el eje vertical. |
| `ax.set_xticks(dias)` | Muestra los cinco días como marcas en el eje X. |
| `ax.set_ylim(0, 20)` | Fija los límites del eje Y, dejando espacio sobre el valor máximo. |
| `ax.set_yticks(range(0, 21, 4))` | Coloca marcas en 0, 4, 8, 12, 16 y 20. En `range`, el 21 no se incluye. |
| `ax.grid(axis="y", linestyle=":", alpha=0.35)` | Añade líneas horizontales punteadas y discretas. |
| `ax.set_axisbelow(True)` | Sitúa la cuadrícula detrás de la línea y los puntos. |
| `ax.legend(loc="upper left")` | Muestra la leyenda en la esquina superior izquierda. |

### 4.5. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que los textos queden cortados. `fig.savefig("Matplotlib-lineas.png", dpi=160)` guarda el gráfico como imagen PNG; `dpi=160` indica la resolución de exportación en puntos por pulgada.

Por último, `plt.show()` muestra el gráfico y `plt.close(fig)` cierra la figura para liberar recursos. Si tu entorno no abre una ventana gráfica, puedes consultar directamente el PNG guardado.

## 5. Practica y comprueba

**Ejercicio:** modifica el gráfico para que la línea sea **continua** y los puntos sean **cuadrados**, manteniendo los colores, las etiquetas y la cuadrícula. ¿Cambian los valores representados?

<details>
<summary>Ver solución</summary>

En la llamada a `ax.plot()`, cambia únicamente estos dos argumentos:

```python
linestyle="-",  # Línea continua.
marker="s",     # Marcadores cuadrados.
```

Los demás argumentos y el resto del código se mantienen igual. El aspecto cambia, pero **los datos siguen siendo 8, 12, 10, 16 y 14**.


![Solución: Gráfico de líneas](assets/graficos/Matplotlib-lineas-solucion.png)

</details>

---

Referencia: [documentación oficial](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.plot.html).

---

[⬅️ 📊 Gráfico de barras apilada](📊-Matplotlib-barras-apiladas) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📊 Histograma ➡️](📊-Matplotlib-histograma)


