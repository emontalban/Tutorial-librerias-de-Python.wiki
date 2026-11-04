![Diagrama de caja (boxplot)](assets/images/Diagrama-de-caja.png)

---

## 1. Qué es y cuándo utilizarlo

Un diagrama de caja resume una distribución mediante la mediana, los cuartiles y los bigotes. Es útil para comparar grupos, su dispersión y los posibles valores atípicos sin dibujar cada observación.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Guarda el siguiente ejemplo en un archivo llamado `Matplotlib-caja.py`. Los datos están incluidos en el programa, así que no necesitas descargar un CSV.

```python
import matplotlib.pyplot as plt

grupo_a = [2, 3, 4, 4, 5, 6, 20]
grupo_b = [3, 4, 5, 6, 7, 8, 9]

fig, ax = plt.subplots(figsize=(8, 5))

resultado = ax.boxplot(
    [grupo_a, grupo_b], tick_labels=["Grupo A", "Grupo B"],
    whis=1.5, patch_artist=True, showmeans=True,
    medianprops={"color": "#252A34", "linewidth": 2.5},
    meanprops={"marker": "D", "markerfacecolor": "#EFAE54",
               "markeredgecolor": "#252A34"},
    flierprops={"marker": "o", "markerfacecolor": "#E97676",
                "markeredgecolor": "#9C3535", "markersize": 8}
)

for caja, color in zip(resultado["boxes"], ["#AFC5F2", "#B7DFC9"]):
    caja.set_facecolor(color)
    caja.set_edgecolor("#586477")

ax.set_title("Distribución de importes por grupo", fontsize=14, weight="bold")
ax.set_ylabel("Importe (€)")
ax.set_ylim(0, 23)
ax.grid(axis="y", alpha=0.25, linestyle="--")
ax.set_axisbelow(True)

fig.tight_layout()
fig.savefig("Matplotlib-caja.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la carpeta donde se encuentra:

```bash
python Matplotlib-caja.py
```

El programa mostrará el gráfico y guardará `Matplotlib-caja.png` en la carpeta actual. Si existe un archivo con ese nombre, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del diagrama de caja (boxplot)](assets/graficos/Matplotlib-caja.png)

En ambos grupos la mediana es distinta: Grupo A tiene 4 € y Grupo B tiene 6 €. En el Grupo A, el valor 20 € aparece separado como un posible valor atípico según la regla de 1,5 veces el rango intercuartílico. **No significa necesariamente que sea un dato erróneo**.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

Cada lista (`grupo_a`, `grupo_b`) contiene siete observaciones de un grupo. `ax.boxplot([grupo_a, grupo_b])` dibuja una caja por lista, sin emparejar los elementos de ambos grupos.

### 4.2. Crear la figura y personalizar el gráfico

`fig, ax = plt.subplots(figsize=(8, 5))` crea la figura (`fig`) y el área de dibujo (`ax`). `figsize` indica el ancho y el alto en pulgadas. `ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` añaden los textos; `ax.grid()` dibuja una cuadrícula de referencia. `ax.set_axisbelow(True)` coloca la cuadrícula detrás de los datos.

| Elemento | Explicación |
|---|---|
| `whis=1.5` | Extiende los bigotes hasta las observaciones más extremas dentro de Q1 − 1,5 × RIC y Q3 + 1,5 × RIC. |
| `patch_artist=True` | Permite rellenar cada caja con un color. |
| `showmeans=True` | Muestra la media, además de la mediana. |
| `medianprops` | Personaliza la línea de la mediana. |
| `meanprops` | Personaliza el símbolo de la media. |
| `flierprops` | Personaliza los puntos que quedan fuera de los bigotes. |

La caja va del primer cuartil (Q1, 25 %) al tercer cuartil (Q3, 75 %); la línea interior es la mediana (Q2, 50 %). **RIC = Q3 − Q1**. Los bigotes no llegan siempre al mínimo y máximo. El rombo muestra la media y el punto rojo aislado indica un posible dato atípico. Según la versión de Matplotlib, el parámetro moderno para los nombres es `tick_labels` (desde Matplotlib 3.9).

### 4.3. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que se recorten títulos y etiquetas. `fig.savefig(..., dpi=160)` guarda una imagen PNG con buena resolución. `plt.show()` muestra el gráfico y `plt.close(fig)` libera la figura. Guardamos antes de mostrar por compatibilidad con distintos entornos.

## 5. Practica y comprueba

**Ejercicio:** Oculta el rombo que muestra la media. ¿Qué elementos permanecen?

<details>
<summary>Ver solución</summary>

Cambia `showmeans=True` por `showmeans=False`. Desaparecen los rombos de la media, pero se mantienen las cajas, las líneas de mediana, los bigotes y el punto atípico.

Vuelve a ejecutar el programa después del cambio para comprobar el resultado.

![Resultado del diagrama de caja (boxplot)](assets/graficos/Matplotlib-caja-solucion.png)

</details>

Referencia: [documentación oficial de Matplotlib](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.boxplot.html).

---

[⬅️ Gráfico circular o de queso](🥧-Matplotlib-circular) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📊 Diagrama de violín ➡️](📊-Matplotlib-violin)


- [🥧 Gráfico circular o de queso](🥧-Matplotlib-circular)
- [📊 Diagrama de caja](📊-Matplotlib-caja)
- [📊 Diagrama de violín](📊-Matplotlib-violin)
