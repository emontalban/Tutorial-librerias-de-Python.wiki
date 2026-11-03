# 📊 Gráfico de barras · Matplotlib

## 1. Qué es y cuándo utilizarlo

Compara cantidades de categorías distintas. Una categoría es un nombre, como Leche o Pan; la altura de su barra representa un número.

Antes de empezar, lee [📖 los fundamentos de Matplotlib](📖-Matplotlib-fundamentos). Esta página es una lección independiente y su código incluye todos los datos.

## 2. Resultado del ejemplo

![Gráfico de barras: resultado del código de esta página](assets/graficos/Matplotlib-barras.png)

Fruta tiene 15 unidades, Leche 12 y Pan 8. El eje vertical comienza en cero para comparar longitudes correctamente.

## 3. Código completo, listo para ejecutar

Activa tu entorno virtual y ejecuta `python -m pip install pandas matplotlib` si todavía no tienes las librerías. Copia el siguiente código en `Matplotlib-barras.py`, guarda el archivo y ejecuta `python Matplotlib-barras.py` desde esa carpeta. Los comandos se escriben en la terminal; el bloque siguiente se escribe en el archivo Python.

```python
import pandas as pd
import matplotlib.pyplot as plt

productos = ["Leche", "Pan", "Fruta"]
unidades = [12, 8, 15]

fig, ax = plt.subplots(figsize=(7, 4.5))
ax.bar(productos, unidades, width=0.6, color="teal")
ax.set_xlabel("Producto")
ax.set_ylabel("Unidades")
ax.set_title('Gráfico de barras')
fig.tight_layout()
fig.savefig("Matplotlib-barras.png", dpi=140)
plt.show()
plt.close(fig)
```

El archivo `Matplotlib-barras.png` se guardará en la carpeta desde la que ejecutes el comando. Si ya existe, se sobrescribirá. En un entorno sin ventana gráfica puedes consultar ese PNG.

## 4. Entender los datos desde cero

Las líneas anteriores al dibujo crean los datos de esta lección. `=` asigna un valor a un nombre. Los corchetes `[...]` construyen listas ordenadas; las comas separan sus elementos. Los textos van entre comillas y los números se escriben sin ellas. El primer elemento de una lista se empareja con el primero de la otra, y así sucesivamente.

Los datos son pequeños e inventados para que puedas comprobarlos a mano. No necesitas un archivo externo. Pandas se importa para mantener el entorno del tutorial, aunque este ejemplo utiliza directamente listas de Python.

## 5. Método y parámetros del gráfico

| Parte de la llamada | Qué significa |
|---|---|
| `productos` | Lista de nombres que coloca cada barra en el eje horizontal. |
| `unidades` | Lista de alturas, en el mismo orden y con la misma longitud. |
| `width=0.6` | Anchura de cada barra; cambia su aspecto, no su valor. |
| `color="teal"` | Color verde azulado; acepta también otros nombres de color. |

Un argumento con nombre se escribe `nombre=valor` dentro de una llamada. Cambiar una opción de aspecto, como color o tamaño, no cambia los datos originales.



## 6. Crear, mostrar y guardar la figura

`import matplotlib.pyplot as plt` carga el módulo de dibujo con el alias `plt`. `plt.subplots(figsize=(7, 4.5))` crea dos objetos: `fig`, la figura completa, y `ax`, la zona de dibujo con sus ejes. `fig, ax =` guarda cada uno por separado. `figsize` recibe ancho y alto en pulgadas; la pareja entre paréntesis es una tupla.

La llamada de dibujo utiliza los datos y las opciones de la tabla de parámetros. `ax.set_title()` escribe el título. Cuando aparecen, `set_xlabel()` y `set_ylabel()` describen los ejes; no cambian los datos.

`fig.tight_layout()` ajusta márgenes para reducir recortes. `fig.savefig()` guarda un PNG: `dpi=140` indica puntos por pulgada. `plt.show()` muestra el gráfico y puede esperar a que cierres su ventana. `plt.close(fig)` libera los recursos de esa figura. Guardamos antes de mostrarla para conservar la imagen aunque se cierre la ventana.

## 7. Diferencias y errores habituales

El histograma agrupa números en intervalos; aquí cada barra corresponde a un nombre elegido.

Si las dos listas tienen longitudes distintas, no se pueden emparejar categorías y alturas.

## 8. Practica y comprueba

Cambia la anchura a 0.9 y el color a orange. ¿Cambian las cantidades?

<details>
<summary>Ver solución y cómo probarla</summary>

Sustituye o modifica la línea correspondiente del código completo; este fragmento utiliza las variables que se crean allí. Ejecuta otra vez y compara con la imagen original.

```python
ax.bar(productos, unidades, width=0.9, color="orange")
```

Comprueba el cambio mirando los ejes y las etiquetas, además del aspecto. Si solo has cambiado una opción visual, las cantidades representadas deben ser las mismas.

</details>

Referencia: [documentación oficial de bar()](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.bar.html). Ejemplo comprobado con Matplotlib 3.11.2 y Seaborn 0.13.2; las opciones de Seaborn de estas lecciones se refieren a la serie 0.13.

---

[📖 ⬅️ Anterior](📖-Matplotlib-fundamentos.md) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib.md) | [📊 Siguiente ➡️](📊-Matplotlib-barras-horizontales.md)
