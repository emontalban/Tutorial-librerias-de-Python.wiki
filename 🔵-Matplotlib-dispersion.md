![Gráfico de dispersión](assets/images/grafico-de-dispersion.png)

---

## 1. Qué es y cuándo utilizarlo

Un gráfico de dispersión representa pares de valores numéricos mediante puntos, sin unirlos entre sí. Permite explorar relaciones, tendencias, agrupaciones y observaciones alejadas del resto. Una asociación visual **no demuestra causalidad**.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Guarda el siguiente ejemplo en un archivo llamado `Matplotlib-dispersion.py`. Los datos están incluidos en el programa, así que no necesitas descargar un CSV.

```python
import matplotlib.pyplot as plt

precios = [1, 2, 3, 4, 5, 6]
unidades = [12, 10, 11, 7, 8, 4]

fig, ax = plt.subplots(figsize=(8, 5))

ax.scatter(precios, unidades, s=125, color="#E45858",
           alpha=0.85, edgecolors="#1e66bf", linewidths=1.3)

# Identificamos cada punto por su precio.
for precio, cantidad in zip(precios, unidades):
    ax.annotate(f"{precio} €", (precio, cantidad), xytext=(8, 8),
                textcoords="offset points", fontsize=9)

ax.set_title("Relación entre precio y unidades", fontsize=14, weight="bold")
ax.set_xlabel("Precio (€)")
ax.set_ylabel("Unidades")
ax.set_xlim(0, 7)
ax.set_ylim(0, 15)
ax.set_xticks(precios)
ax.grid(alpha=0.25, linestyle="--")
ax.set_axisbelow(True)

fig.tight_layout()
fig.savefig("Matplotlib-dispersion.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la carpeta donde se encuentra:

```bash
python Matplotlib-dispersion.py
```

El programa mostrará el gráfico y guardará `Matplotlib-dispersion.png` en la carpeta actual. Si existe un archivo con ese nombre, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del gráfico de dispersión](assets/graficos/Matplotlib-dispersion.png)

Los puntos muestran que en este ejemplo inventado los precios más altos suelen corresponderse con menos unidades. Por ejemplo, a 1 € hay 12 unidades y a 6 € hay 4. Aunque se aprecia una tendencia descendente, estos seis datos no prueban que el precio sea la causa de la variación.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

Los dos primeros elementos forman el punto `(1, 12)`; los segundos, `(2, 10)`; y así sucesivamente. Ambas listas deben tener la misma longitud.

### 4.2. Crear la figura y personalizar el gráfico

`fig, ax = plt.subplots(figsize=(8, 5))` crea la figura (`fig`) y el área de dibujo (`ax`). `figsize` indica el ancho y el alto en pulgadas. `ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` añaden los textos; `ax.grid()` dibuja una cuadrícula de referencia. `ax.set_axisbelow(True)` coloca la cuadrícula detrás de los datos.

| Elemento | Explicación |
|---|---|
| `ax.scatter(precios, unidades)` | Dibuja un punto por cada pareja de valores. |
| `s=125` | Establece el área de cada marcador en puntos al cuadrado, no su radio. |
| `alpha=0.85` | Controla la opacidad del marcador. |
| `edgecolors` | Selecciona el color del borde. |
| `linewidths=1.3` | Controla el grosor del borde de cada punto. |
| `ax.annotate(...)` | Añade una etiqueta cercana a cada observación. |

`zip(precios, unidades)` permite recorrer ambos valores juntos. A diferencia de `plot()`, `scatter()` no conecta las observaciones: aquí el orden de la lista no representa una secuencia temporal. Si varios pares coinciden, sus puntos pueden superponerse.

### 4.3. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que se recorten títulos y etiquetas. `fig.savefig(..., dpi=160)` guarda una imagen PNG con buena resolución. `plt.show()` muestra el gráfico y `plt.close(fig)` libera la figura. Guardamos antes de mostrar por compatibilidad con distintos entornos.

## 5. Practica y comprueba

**Ejercicio:** Haz los puntos más pequeños y más transparentes sin modificar las observaciones.

<details>
<summary>Ver solución</summary>

En `ax.scatter(...)`, cambia `s=125` por `s=40` y `alpha=0.85` por `alpha=0.45`.  
 Las coordenadas permanecen iguales; solo cambia su aspecto.

Vuelve a ejecutar el programa después del cambio para comprobar el resultado.

![Resultado del gráfico de dispersión](assets/graficos/Matplotlib-dispersion-solucion.png)

</details>

Referencia: [documentación oficial de Matplotlib](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.scatter.html).

---

[⬅️ 📊 Histograma](📊-Matplotlib-histograma) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [🥧 Gráfico circular o de queso ➡️](🥧-Matplotlib-circular)


