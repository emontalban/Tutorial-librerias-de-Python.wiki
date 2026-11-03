
![Un panda pinta un gráfico de barras](assets/images/Barras-horizontales.png)

---

## 1. Qué es y cuándo utilizarlo

Es una comparación por categorías con las barras extendidas de izquierda a derecha. Resulta útil para nombres largos.


## 2. Resultado del ejemplo

![Gráfico de barras horizontales: resultado del código de esta página](assets/graficos/Matplotlib-barras-horizontales.png)

La barra de Fruta alcanza 15 en el eje horizontal. La primera categoría aparece abajo de forma predeterminada.

## 3. Código completo, listo para ejecutar

Activa tu entorno virtual y ejecuta `python -m pip install pandas matplotlib` si todavía no tienes las librerías.

```python
import pandas as pd
import matplotlib.pyplot as plt

productos = ["Leche entera", "Pan integral", "Fruta de temporada"]
unidades = [12, 8, 15]

fig, ax = plt.subplots(figsize=(7, 4.5))
ax.barh(productos, unidades, height=0.6, color="teal")
ax.set_xlabel("Unidades")
ax.set_ylabel("Producto")
ax.set_title('Gráfico de barras horizontales')
fig.tight_layout()
fig.savefig("Matplotlib-barras-horizontales.png", dpi=140)
plt.show()
plt.close(fig)
```

El archivo `Matplotlib-barras-horizontales.png` se guardará en la carpeta desde la que ejecutes el comando. Si ya existe, se sobrescribirá. En un entorno sin ventana gráfica puedes consultar ese PNG.

## 4. Entender los datos desde cero

Las líneas anteriores al dibujo crean los datos de esta lección. `=` asigna un valor a un nombre. Los corchetes `[...]` construyen listas ordenadas; las comas separan sus elementos. Los textos van entre comillas y los números se escriben sin ellas. El primer elemento de una lista se empareja con el primero de la otra, y así sucesivamente.

Los datos son pequeños e inventados para que puedas comprobarlos a mano. No necesitas un archivo externo. Pandas se importa para mantener el entorno del tutorial, aunque este ejemplo utiliza directamente listas de Python.

## 5. Método y parámetros del gráfico

| Parte de la llamada | Qué significa |
|---|---|
| `productos` | Categorías del eje vertical. |
| `unidades` | Longitudes horizontales de las barras. |
| `height=0.6` | Grosor vertical de cada barra; no es la cantidad vendida. |
| `color="teal"` | Color de las barras. |

Un argumento con nombre se escribe `nombre=valor` dentro de una llamada. Cambiar una opción de aspecto, como color o tamaño, no cambia los datos originales.

`invert_yaxis()` invierte el sentido del eje vertical; no cambia los valores de la tabla.

## 6. Crear, mostrar y guardar la figura

`import matplotlib.pyplot as plt` carga el módulo de dibujo con el alias `plt`. `plt.subplots(figsize=(7, 4.5))` crea dos objetos: `fig`, la figura completa, y `ax`, la zona de dibujo con sus ejes. `fig, ax =` guarda cada uno por separado. `figsize` recibe ancho y alto en pulgadas; la pareja entre paréntesis es una tupla.

La llamada de dibujo utiliza los datos y las opciones de la tabla de parámetros. `ax.set_title()` escribe el título. Cuando aparecen, `set_xlabel()` y `set_ylabel()` describen los ejes; no cambian los datos.

`fig.tight_layout()` ajusta márgenes para reducir recortes. `fig.savefig()` guarda un PNG: `dpi=140` indica puntos por pulgada. `plt.show()` muestra el gráfico y puede esperar a que cierres su ventana. `plt.close(fig)` libera los recursos de esa figura. Guardamos antes de mostrarla para conservar la imagen aunque se cierre la ventana.

## 7. Diferencias y errores habituales

bar() pone la cantidad en el eje vertical; barh() la pone en el horizontal. La información es la misma.

No etiquetes el eje horizontal como Producto: aquí contiene las unidades.

## 8. Practica y comprueba

Añade ax.invert_yaxis() después de dibujar y observa el orden de los nombres.

<details>
<summary>Ver solución y cómo probarla</summary>

Sustituye o modifica la línea correspondiente del código completo; este fragmento utiliza las variables que se crean allí. Ejecuta otra vez y compara con la imagen original.

```python
ax.invert_yaxis()
```

![Solución: Gráfico de barras agrupadas](assets/graficos/Matplotlib-barras-agrupadas-solucion.png)

Comprueba el cambio mirando los ejes y las etiquetas, además del aspecto. Si solo has cambiado una opción visual, las cantidades representadas deben ser las mismas.

</details>

Referencia: [documentación oficial de barh()](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.barh.html). Ejemplo comprobado con Matplotlib 3.11.2 y Seaborn 0.13.2; las opciones de Seaborn de estas lecciones se refieren a la serie 0.13.

---

[ ⬅️ Grafico de barras](📊-Matplotlib-barras) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [ Grafico de Barras Agrupadas ➡️](📊-Matplotlib-barras-agrupadas)
