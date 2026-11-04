![Gráfico con barras de error](assets/images/Barras-agrupadas.pngarras-de-error.png)

---

## 1. Qué es y cuándo utilizarlo

Un gráfico con barras de error muestra valores centrales y una medida adicional de variabilidad o incertidumbre. Es importante indicar si las barras representan desviación estándar, error estándar, intervalos de confianza u otra medida: **no significan lo mismo**.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Guarda el siguiente ejemplo en un archivo llamado `Matplotlib-barras-de-error.py`. Los datos están incluidos en el programa, así que no necesitas descargar un CSV.

```python
import matplotlib.pyplot as plt

# Datos ficticios: media y desviación estándar de cada día.
dias = [1, 2, 3, 4]
medias = [10, 12, 11, 15]
desviaciones = [1, 2, 1.5, 2.5]

fig, ax = plt.subplots(figsize=(8, 5))

ax.errorbar(dias, medias, yerr=desviaciones,
            fmt="o-", color="#6B55A1", ecolor="#EA7E73",
            linewidth=2, markersize=8, markerfacecolor="#F2B65D",
            capsize=6, capthick=2, elinewidth=2,
            label="Media ± desviación estándar")

for dia, media in zip(dias, medias):
    ax.annotate(str(media), (dia, media), xytext=(12, 4),
                textcoords="offset points", fontsize=10)

ax.set_title("Medias diarias y variabilidad", fontsize=14, weight="bold")
ax.set_xlabel("Día")
ax.set_ylabel("Importe medio (€)")
ax.set_xticks(dias)
ax.set_ylim(6, 20)
ax.legend(loc="upper left")
ax.grid(axis="y", alpha=0.25, linestyle="--")
ax.set_axisbelow(True)

fig.tight_layout()
fig.savefig("Matplotlib-barras-de-error.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la carpeta donde se encuentra:

```bash
python Matplotlib-barras-de-error.py
```

El programa mostrará el gráfico y guardará `Matplotlib-barras-de-error.png` en la carpeta actual. Si existe un archivo con ese nombre, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del gráfico con barras de error](assets/graficos/Matplotlib-barras-de-error.png)

En el día 2 la media es 12 € y la desviación estándar indicada es 2 €. Por tanto, la barra se dibuja desde 10 € hasta 14 €. En el día 4 va desde 12,5 € hasta 17,5 €. Estos intervalos describen media ± desviación estándar y **no son intervalos de confianza**.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

Las listas `dias`, `medias` y `desviaciones` tienen cuatro elementos. Cada posición corresponde a un día: `medias[1]` vale 12 y `desviaciones[1]` vale 2.

### 4.2. Crear la figura y personalizar el gráfico

`fig, ax = plt.subplots(figsize=(8, 5))` crea la figura (`fig`) y el área de dibujo (`ax`). `figsize` indica el ancho y el alto en pulgadas. `ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` añaden los textos; `ax.grid()` dibuja una cuadrícula de referencia. `ax.set_axisbelow(True)` coloca la cuadrícula detrás de los datos.

| Elemento | Explicación |
|---|---|
| `ax.errorbar(...)` | Dibuja puntos centrales con barras de error. |
| `yerr=desviaciones` | Indica cuánto se extiende la barra por encima y por debajo de cada media. |
| `fmt="o-"` | Dibuja puntos circulares unidos por una línea continua. |
| `ecolor` | Selecciona el color de las barras de error. |
| `capsize=6` y `capthick=2` | Configuran el tamaño y grosor de los remates horizontales. |
| `elinewidth=2` | Establece el grosor de las líneas de error. |

`yerr` recibe distancias, no límites absolutos. En el día 2 escribimos `yerr=2`, no `[10, 14]`. Para intervalos asimétricos se utilizaría una estructura diferente. Una barra de desviación estándar no debe interpretarse automáticamente como el rango de todos los datos.

### 4.3. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que se recorten títulos y etiquetas. `fig.savefig(..., dpi=160)` guarda una imagen PNG con buena resolución. `plt.show()` muestra el gráfico y `plt.close(fig)` libera la figura. Guardamos antes de mostrar por compatibilidad con distintos entornos.

## 5. Practica y comprueba

**Ejercicio:** Quita la línea que une los puntos, pero conserva los círculos y las barras de error.

<details>
<summary>Ver solución</summary>

En la llamada a `ax.errorbar()` cambia `fmt="o-"` por `fmt="o"`. Los valores y la incertidumbre representada no cambian; solo desaparece la línea de unión.

Vuelve a ejecutar el programa después del cambio para comprobar el resultado.

![Resultado del gráfico con barras de error](assets/graficos/Matplotlib-barras-de-error-solucion.png)

</details>

Referencia: [documentación oficial de Matplotlib](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.errorbar.html).

---

[⬅️ 📊 Gráfico de área apilada](📊-Matplotlib-area-apilada) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [🗺️ Mapa de calor ➡️](🗺️-Matplotlib-mapa-de-calor)


