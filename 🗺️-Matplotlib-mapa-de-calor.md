![Mapa de calor](assets/images/Mapa-de-calor.png)

---

## 1. Qué es y cuándo utilizarlo

Un mapa de calor utiliza una escala de colores para representar valores de una matriz. Cada celda se encuentra en la intersección de una fila y una columna; su color indica la magnitud del dato. Es útil para detectar diferencias y patrones entre muchas combinaciones.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Guarda el siguiente ejemplo en un archivo llamado `Matplotlib-mapa-de-calor.py`. Los datos están incluidos en el programa, así que no necesitas descargar un CSV.

```python
import matplotlib.pyplot as plt

# Cada fila es un día y cada columna un producto.
matriz = [[4, 7, 2],
          [8, 3, 6]]
productos = ["Leche", "Pan", "Fruta"]
dias = ["Lunes", "Martes"]

fig, ax = plt.subplots(figsize=(8, 4.5))

imagen = ax.imshow(matriz, cmap="YlGnBu", vmin=0, vmax=10,
                   aspect="auto")

ax.set_xticks(range(len(productos)), productos)
ax.set_yticks(range(len(dias)), dias)

# Escribimos los valores dentro de cada celda.
for fila, valores in enumerate(matriz):
    for columna, valor in enumerate(valores):
        color_texto = "white" if valor >= 6 else "#203040"
        ax.text(columna, fila, str(valor), ha="center", va="center",
                color=color_texto, fontsize=14, weight="bold")

fig.colorbar(imagen, ax=ax, label="Unidades")
ax.set_title("Unidades por producto y día", fontsize=14, weight="bold")
ax.set_xlabel("Producto")
ax.set_ylabel("Día")

fig.tight_layout()
fig.savefig("Matplotlib-mapa-de-calor.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la carpeta donde se encuentra:

```bash
python Matplotlib-mapa-de-calor.py
```

El programa mostrará el gráfico y guardará `Matplotlib-mapa-de-calor.png` en la carpeta actual. Si existe un archivo con ese nombre, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del mapa de calor](assets/graficos/Matplotlib-mapa-de-calor.png)

La celda situada en Martes y Leche vale 8, mientras que la de Lunes y Fruta vale 2. La primera aparece más oscura dentro de la paleta elegida. Además de los colores, los números dentro de las celdas permiten conocer la cantidad exacta.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

`matriz` contiene **2 filas × 3 columnas**: la primera fila `[4, 7, 2]` corresponde a Lunes y la segunda `[8, 3, 6]` a Martes. Las columnas siguen el orden de `productos`: Leche, Pan y Fruta.

### 4.2. Crear la figura y personalizar el gráfico

`fig, ax = plt.subplots(figsize=(8, 5))` crea la figura (`fig`) y el área de dibujo (`ax`). `figsize` indica el ancho y el alto en pulgadas. `ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` añaden los textos; `ax.grid()` dibuja una cuadrícula de referencia. `ax.set_axisbelow(True)` coloca la cuadrícula detrás de los datos.

| Elemento | Explicación |
|---|---|
| `ax.imshow(matriz)` | Convierte la matriz de números en una cuadrícula coloreada. |
| `cmap="YlGnBu"` | Selecciona la paleta que va de amarillo a verde y azul. |
| `vmin=0, vmax=10` | Fija los extremos de la escala de color para comparar valores con el mismo criterio. |
| `aspect="auto"` | Permite adaptar la forma de las celdas al área del gráfico. |
| `ax.set_xticks(...)` y `ax.set_yticks(...)` | Sustituyen posiciones numéricas por nombres. |
| `fig.colorbar(imagen, ax=ax)` | Añade la escala que traduce los colores a cantidades. |
| `ax.text(...)` | Escribe cada número dentro de su celda. |

`enumerate(matriz)` entrega el índice de cada fila y sus valores. El segundo `enumerate(valores)` recorre las columnas. Así, `ax.text(columna, fila, ...)` sitúa cada número en su posición correcta. Si comparas varios mapas, mantén `vmin` y `vmax` constantes para que el mismo color signifique el mismo valor.

### 4.3. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que se recorten títulos y etiquetas. `fig.savefig(..., dpi=160)` guarda una imagen PNG con buena resolución. `plt.show()` muestra el gráfico y `plt.close(fig)` libera la figura. Guardamos antes de mostrar por compatibilidad con distintos entornos.

## 5. Practica y comprueba

**Ejercicio:** Cambia la paleta de colores a `viridis` sin modificar los números ni la escala.

<details>
<summary>Ver solución</summary>

Sustituye `cmap="YlGnBu"` por `cmap="viridis"` en `ax.imshow(...)`. Los valores de la matriz no cambian, aunque sí la apariencia. Si cambias de paleta, revisa también el contraste de los números escritos sobre las celdas.

Vuelve a ejecutar el programa después del cambio para comprobar el resultado.

![Resultado del mapa de calor](assets/graficos/Matplotlib-mapa-de-calor-solucion.png)

---

</details>

Referencia: [documentación oficial de Matplotlib](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.imshow.html).

---

[⬅️ 📊 Gráfico con barras de error](📊-Matplotlib-barras-de-error) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📑 Siguiente ➡️](📑-Graficos-con-Matplotlib)
