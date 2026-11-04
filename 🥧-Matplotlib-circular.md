![Gráfico circular (o de sectores)](assets/images/Circular.png)

---

## 1. Qué es y cuándo utilizarlo

Un gráfico circular divide un total en sectores proporcionales a sus valores. Es apropiado cuando hay pocas categorías mutuamente excluyentes y queremos destacar qué parte del total representa cada una.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Guarda el siguiente ejemplo en un archivo llamado `Matplotlib-circular.py`. Los datos están incluidos en el programa, así que no necesitas descargar un CSV.

```python
import matplotlib.pyplot as plt

categorias = ["Lácteos", "Panadería", "Fruta"]
importes = [30, 20, 50]
colores = ["#75B9C7", "#F3BA73", "#AD98D9"]

fig, ax = plt.subplots(figsize=(8, 5))

sectores, textos, porcentajes = ax.pie(
    importes, labels=categorias, colors=colores,
    autopct="%1.0f%%", startangle=90,
    explode=[0, 0, 0.06], pctdistance=0.65,
    wedgeprops={"edgecolor": "white", "linewidth": 2},
    textprops={"fontsize": 11}
)

for porcentaje in porcentajes:
    porcentaje.set_weight("bold")
    porcentaje.set_color("#273345")

ax.set_aspect("equal")
ax.set_title("Distribución del gasto por categoría (100 €)",
             fontsize=14, weight="bold")

fig.tight_layout()
fig.savefig("Matplotlib-circular.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la carpeta donde se encuentra:

```bash
python Matplotlib-circular.py
```

El programa mostrará el gráfico y guardará `Matplotlib-circular.png` en la carpeta actual. Si existe un archivo con ese nombre, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del gráfico circular (o de sectores)](assets/graficos/Matplotlib-circular.png)

La suma es 100 €. Fruta representa 50 €, es decir, el 50 % del total; Lácteos 30 % y Panadería 20 %. El sector de Fruta aparece ligeramente separado para destacarlo, pero su porcentaje no cambia.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

`categorias` contiene los nombres de los sectores y `importes` sus cantidades correspondientes. El orden de ambas listas importa: Lácteos corresponde a 30, Panadería a 20 y Fruta a 50.

### 4.2. Crear la figura y personalizar el gráfico

`fig, ax = plt.subplots(figsize=(8, 5))` crea la figura (`fig`) y el área de dibujo (`ax`). `figsize` indica el ancho y el alto en pulgadas. `ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` añaden los textos; `ax.grid()` dibuja una cuadrícula de referencia. `ax.set_axisbelow(True)` coloca la cuadrícula detrás de los datos.

| Elemento | Explicación |
|---|---|
| `ax.pie(importes, ...)` | Dibuja un sector por cada valor positivo. |
| `labels=categorias` | Añade el nombre de cada sector. |
| `autopct="%1.0f%%"` | Escribe el porcentaje sin decimales; `%%` representa el signo %. |
| `colors=colores` | Asigna los colores en el mismo orden que las categorías. |
| `startangle=90` | Gira el comienzo del primer sector 90 grados. |
| `explode=[0, 0, 0.06]` | Separa ligeramente solo el tercer sector. |
| `wedgeprops` | Configura los bordes blancos entre sectores. |
| `ax.set_aspect("equal")` | Mantiene la misma escala horizontal y vertical para que el círculo no se deforme. |

Matplotlib calcula el porcentaje dividiendo cada importe por la suma total. Por ejemplo, `30 / 100 × 100 = 30 %`. Para comparar cantidades muy parecidas suele resultar más fácil usar barras. Evita sectores con valores negativos, totales nulos o categorías que se solapan.

### 4.3. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que se recorten títulos y etiquetas. `fig.savefig(..., dpi=160)` guarda una imagen PNG con buena resolución. `plt.show()` muestra el gráfico y `plt.close(fig)` libera la figura. Guardamos antes de mostrar por compatibilidad con distintos entornos.

## 5. Practica y comprueba

**Ejercicio:** Duplica todos los importes: cambia la lista a `[60, 40, 100]`. ¿Cambian los porcentajes?

<details>
<summary>Ver solución</summary>

Sustituye `importes = [30, 20, 50]` por `importes = [60, 40, 100]`. El total pasa a 200 €, pero los porcentajes siguen siendo 30 %, 20 % y 50 %. Actualiza también el título a `(200 €)` para que no muestre un total incorrecto.

Vuelve a ejecutar el programa después del cambio para comprobar el resultado.

![Resultado del gráfico circular (o de sectores)](assets/graficos/Matplotlib-circular-solucion.png)

</details>

--- 

Referencia: [documentación oficial de Matplotlib](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.pie.html).

---

[⬅️ 📈 Gráfico de líneas](📈-Matplotlib-lineas) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) |[🔵 Gráfico de dispersión➡️](🔵-Matplotlib-dispersion)


