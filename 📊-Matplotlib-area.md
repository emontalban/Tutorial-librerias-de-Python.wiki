![Gráfico de área](assets/images/Grafico-de-area.png)

---

## 1. Qué es y cuándo utilizarlo

Un gráfico de área muestra la evolución de una magnitud a través de una secuencia y colorea la superficie comprendida entre la curva y un nivel de referencia. Es útil cuando quieres destacar la magnitud de una serie a lo largo del tiempo.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Guarda el siguiente ejemplo en un archivo llamado `Matplotlib-area.py`. Los datos están incluidos en el programa, así que no necesitas descargar un CSV.

```python
import matplotlib.pyplot as plt

# Importe registrado durante cinco días.
dias = [1, 2, 3, 4, 5]
importes = [8, 12, 10, 16, 14]

fig, ax = plt.subplots(figsize=(8, 5))

# Rellenamos hasta el eje horizontal y dibujamos el borde superior.
ax.fill_between(dias, importes, y2=0, color="#71C5D8", alpha=0.40)
ax.plot(dias, importes, color="#176B91", linewidth=2.5,
        marker="o", markersize=8, markerfacecolor="#F5A65B")

# Escribimos el importe encima de cada punto.
for dia, importe in zip(dias, importes):
    ax.annotate(f"{importe} €", (dia, importe), xytext=(0, 9),
                textcoords="offset points", ha="center", fontsize=10)

ax.set_title("Evolución de los importes diarios", fontsize=14, weight="bold")
ax.set_xlabel("Día")
ax.set_ylabel("Importe (€)")
ax.set_xticks(dias)
ax.set_ylim(0, 20)
ax.grid(axis="y", alpha=0.25, linestyle="--")
ax.set_axisbelow(True)

fig.tight_layout()
fig.savefig("Matplotlib-area.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la carpeta donde se encuentra:

```bash
python Matplotlib-area.py
```

El programa mostrará el gráfico y guardará `Matplotlib-area.png` en la carpeta actual. Si existe un archivo con ese nombre, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del gráfico de área](assets/graficos/Matplotlib-area.png)

El día 1 registra 8 €, el día 4 alcanza el máximo de 16 € y el día 5 baja a 14 €. La línea permite seguir los valores; el relleno destaca su distancia respecto de cero. **La superficie coloreada no equivale a sumar automáticamente los importes diarios**: depende de las distancias entre valores del eje horizontal.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

`dias` indica el eje horizontal (1 a 5) y `importes` contiene los valores verticales en el mismo orden. El punto `(4, 16)` corresponde al cuarto día y a 16 €.

### 4.2. Crear la figura y personalizar el gráfico

`fig, ax = plt.subplots(figsize=(8, 5))` crea la figura (`fig`) y el área de dibujo (`ax`). `figsize` indica el ancho y el alto en pulgadas. `ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` añaden los textos; `ax.grid()` dibuja una cuadrícula de referencia. `ax.set_axisbelow(True)` coloca la cuadrícula detrás de los datos.

| Elemento | Explicación |
|---|---|
| `ax.fill_between(dias, importes, y2=0)` | Colorea el espacio entre la serie y la referencia horizontal 0. |
| `alpha=0.40` | Da al relleno un 40 % de opacidad. |
| `ax.plot(...)` | Dibuja la línea y los marcadores por encima del relleno. |
| `marker="o"` | Coloca un círculo en cada dato. |
| `ax.annotate(...)` | Escribe el valor cerca de cada punto; `xytext` lo desplaza para que no se superponga. |

`zip(dias, importes)` recorre las dos listas a la vez, formando parejas `(día, importe)`. Si cambias `y2=0` por otro valor, cambiará la región rellena, pero no las observaciones originales.

### 4.3. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que se recorten títulos y etiquetas. `fig.savefig(..., dpi=160)` guarda una imagen PNG con buena resolución. `plt.show()` muestra el gráfico y `plt.close(fig)` libera la figura. Guardamos antes de mostrar por compatibilidad con distintos entornos.

## 5. Practica y comprueba

**Ejercicio:** Modifica `y2=0` por `y2=5`. ¿Qué cambia en el gráfico?

<details>
<summary>Ver solución</summary>

Sustituye únicamente la línea del relleno por `ax.fill_between(dias, importes, y2=5, color="#71C5D8", alpha=0.40)`. La zona coloreada empezará en 5 € en lugar de 0 €, mientras que la línea y los datos seguirán siendo los mismos.

Vuelve a ejecutar el programa después del cambio para comprobar el resultado.

![Resultado del gráfico de área](assets/graficos/Matplotlib-area-solucion.png)

</details>

--- 

Referencia: [documentación oficial de Matplotlib](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.fill_between.html).

---

[⬅️ 📊 Diagrama de violín](📊-Matplotlib-violin) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📊 Gráfico de área apilada ➡️](📊-Matplotlib-area-apilada)


