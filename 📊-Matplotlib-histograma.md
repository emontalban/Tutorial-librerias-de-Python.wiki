![Ilustración decorativa de tablas y datos](assets/images/Histograma.png)

## 1. Qué es y cuándo utilizarlo

Un **histograma** muestra cómo se distribuyen los datos numéricos. Divide los valores en **intervalos** (también llamados *bins*) y cuenta cuántas observaciones hay en cada uno.

En este ejemplo tenemos 10 importes de compras, expresados en euros. Queremos averiguar en qué rangos se concentran más registros. **Cada barra representa un intervalo de importes**, no un producto ni una compra concreta.

A diferencia de un gráfico de barras convencional, el histograma representa valores en una escala numérica; por eso, normalmente, las barras están juntas y su anchura corresponde a la amplitud de los intervalos.

## 2. Código completo

Si tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Crea un archivo llamado `Matplotlib-histograma.py` y copia el código:

```python
import matplotlib.pyplot as plt

# Cada número es un importe observado, expresado en euros.
importes = [2, 3, 3, 4, 5, 6, 7, 8, 9, 12]

# Los bordes delimitan los intervalos del histograma.
intervalos = [0, 4, 8, 12]
colores = ["#6C63B5", "#27A5A4", "#F29D68"]

# Creamos la figura y los ejes.
fig, ax = plt.subplots(figsize=(8, 5))
fig.patch.set_facecolor("white")
ax.set_facecolor("#FAFBFD")

# Dibujamos el histograma y guardamos las barras para personalizarlas.
frecuencias, bordes, barras = ax.hist(
    importes, bins=intervalos, edgecolor="white", linewidth=2
)

# Damos un color diferente a cada intervalo.
for barra, color in zip(barras, colores):
    barra.set_facecolor(color)

# Mostramos encima de cada barra cuántos registros contiene.
for barra, frecuencia in zip(barras, frecuencias):
    ax.annotate(
        str(int(frecuencia)),
        xy=(barra.get_x() + barra.get_width() / 2, frecuencia),
        xytext=(0, 7), textcoords="offset points",
        ha="center", va="bottom", fontsize=12, fontweight="bold"
    )

# Personalizamos los ejes y añadimos una cuadrícula discreta.
ax.set_title("Distribución de importes", fontsize=16, fontweight="bold", pad=18)
ax.set_xlabel("Importe (€)")
ax.set_ylabel("Número de registros")
ax.set_xticks(intervalos)
ax.set_yticks(range(0, 6))
ax.set_ylim(0, 5.2)
ax.set_axisbelow(True)
ax.grid(axis="y", linestyle="--", alpha=0.25)
ax.spines["top"].set_visible(False)
ax.spines["right"].set_visible(False)

# Ajustamos, guardamos, mostramos y cerramos la figura.
fig.tight_layout()
fig.savefig("Matplotlib-histograma.png", dpi=160, bbox_inches="tight")
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde su carpeta:

```bash
python Matplotlib-histograma.py
```

Se creará el archivo `Matplotlib-histograma.png` en la carpeta desde la que ejecutes el programa. Si ya existe, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del histograma](assets/graficos/Matplotlib-histograma.png)

Los datos originales son `2, 3, 3, 4, 5, 6, 7, 8, 9, 12`. El histograma los agrupa así:

| Intervalo de importes | Valores incluidos | Número de registros |
|---|---|---:|
| De 0 a menos de 4 € | 2, 3, 3 | **3** |
| De 4 a menos de 8 € | 4, 5, 6, 7 | **4** |
| De 8 a 12 € (incluido) | 8, 9, 12 | **3** |

La barra central es la más alta: **4 registros** corresponden a importes desde 4 € hasta menos de 8 €. El eje horizontal muestra los importes y el vertical, la **frecuencia**, es decir, el número de registros. Los números sobre las barras permiten leer el resultado directamente.

**Importante:** con `bins=[0, 4, 8, 12]`, Matplotlib incluye el límite izquierdo y excluye el derecho en los primeros intervalos: `[0, 4)` y `[4, 8)`. El último es `[8, 12]` e incluye 12. Por eso, el importe 4 pertenece a la segunda barra y el 8 a la tercera.

## 4. Cómo funciona el código

### 4.1. Preparar los datos y los intervalos

`importes` es una **lista de observaciones individuales**: cada número corresponde a un importe registrado. No tenemos que contar las frecuencias manualmente, porque `ax.hist()` lo hace por nosotros.

`intervalos = [0, 4, 8, 12]` contiene los **bordes**, no las alturas de las barras. Cuatro bordes crean tres intervalos. En este caso todos miden 4 €.

### 4.2. Crear y dibujar el histograma

`import matplotlib.pyplot as plt` importa el módulo de Matplotlib que utilizamos para crear gráficos. `fig, ax = plt.subplots(figsize=(8, 5))` crea una figura de 8 pulgadas de ancho y 5 de alto, y una zona de dibujo llamada `ax`.

La instrucción principal es:

```python
frecuencias, bordes, barras = ax.hist(
    importes, bins=intervalos, edgecolor="white", linewidth=2
)
```

| Elemento | Para qué sirve |
|---|---|
| `importes` | Los datos numéricos que queremos agrupar. |
| `bins=intervalos` | Define los límites de los intervalos. |
| `edgecolor="white"` | Colorea de blanco los bordes de las barras. |
| `linewidth=2` | Determina el grosor de esos bordes. |
| `frecuencias` | Contiene el número de observaciones de cada intervalo: `[3., 4., 3.]`. |
| `bordes` | Devuelve los límites utilizados: `[0., 4., 8., 12.]`. |
| `barras` | Contiene los objetos gráficos que representan las barras y permite modificar su aspecto. |

### 4.3. Colores, etiquetas y cuadrícula

La lista `colores` contiene tres códigos de color hexadecimales, uno para cada intervalo. El bucle:

```python
for barra, color in zip(barras, colores):
    barra.set_facecolor(color)
```

recorre **dos secuencias a la vez** mediante `zip()`: a la primera barra le asigna el primer color, a la segunda el segundo y a la tercera el tercero.

El siguiente bucle recorre cada barra junto con su frecuencia. `ax.annotate()` escribe ese número encima de la barra; `xy` indica su posición y `xytext=(0, 7)` lo desplaza 7 puntos hacia arriba. `str(int(frecuencia))` muestra `3` en lugar de `3.0`.

`ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` escriben el título y los nombres de los ejes. `ax.set_xticks(intervalos)` muestra los límites 0, 4, 8 y 12 en el eje horizontal; `ax.set_yticks()` fija las marcas del vertical. `ax.set_ylim(0, 5.2)` deja espacio para las etiquetas.

`ax.grid(axis="y", linestyle="--", alpha=0.25)` añade una cuadrícula horizontal discontinua y tenue. `ax.set_axisbelow(True)` la coloca detrás de las barras. Las instrucciones `ax.spines[...]` ocultan los bordes superior y derecho del gráfico.

### 4.4. Guardar y mostrar el resultado

`fig.tight_layout()` ajusta los márgenes, `fig.savefig()` guarda la imagen como PNG con una resolución de 160 puntos por pulgada y `plt.show()` muestra el gráfico. Finalmente, `plt.close(fig)` cierra la figura y libera recursos. En entornos sin ventana gráfica, puedes abrir el PNG generado.

### 4.5. Qué ocurre al cambiar `bins`

Modificar los intervalos **cambia la forma de agrupar los datos**, no los importes originales. Con intervalos más anchos hay menos barras y se pierde detalle; con intervalos más estrechos puede haber más barras, algunas vacías. Para comparar dos histogramas, conviene comprobar que utilizan los mismos límites y la misma escala.

## 5. Practica y comprueba

Cambia `intervalos = [0, 4, 8, 12]` por `intervalos = [0, 6, 12]`.   
¿Cuántos registros quedan en cada barra?   
¿Por qué el resultado tiene ahora dos barras en lugar de tres?

<details>
<summary>Ver solución</summary>

Sustituye la lista de intervalos y adapta también la lista de colores:

```python
intervalos = [0, 6, 12]
colores = ["#6C63B5", "#27A5A4"]
```

El código restante puede mantenerse. Al ejecutar el programa, obtendrás **dos barras con cinco registros cada una**:

- `[0, 6)`: 2, 3, 3, 4 y 5 → **5 registros**.
- `[6, 12]`: 6, 7, 8, 9 y 12 → **5 registros**.

Hemos pasado de tres intervalos de 4 € a dos intervalos de 6 €. **El conjunto de datos no ha cambiado:** sigue habiendo 10 registros. El archivo `Matplotlib-histograma-solucion.py` incluido en el ZIP reproduce este resultado.

![Solución del ejercicio](assets/graficos/Matplotlib-histograma-solucion.png)

</details>

---

Referencia: [documentación oficial de `Axes.hist()`](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.hist.html).

---
[⬅️ 📈 Gráfico de líneas](📈-Matplotlib-lineas) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [🔵 Gráfico de dispersión ➡️](🔵-Matplotlib-dispersion)
