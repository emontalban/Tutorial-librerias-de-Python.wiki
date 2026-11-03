# 📖 Fundamentos de Matplotlib: figuras y ejes

Matplotlib es una librería de Python que transforma datos en gráficos. No elige por ti qué pregunta responder: primero decide qué quieres comparar y después elige una representación.

## 1. Preparar el entorno

En la terminal, con el entorno virtual activado, ejecuta `python -m pip install matplotlib`. `python -m pip` ejecuta el instalador del Python que estás utilizando; `install` pide instalar el paquete indicado.

Guarda el código Python en un archivo con extensión `.py`. Un comando como `python ejemplo.py` se escribe en la terminal; no forma parte del contenido del archivo.

## 2. El vocabulario del dibujo

| Nombre | Significado |
|---|---|
| Figura, `Figure` | Lienzo completo, que puede contener uno o varios gráficos. |
| Zona de dibujo, `Axes` | Objeto donde dibujamos los datos y configuramos títulos y ejes. |
| Eje horizontal, X | Referencia de izquierda a derecha: días, productos o números, según el gráfico. |
| Eje vertical, Y | Referencia de abajo arriba. Debe indicar qué mide y en qué unidad. |
| Marca o tick | Posición señalada en un eje y, normalmente, su etiqueta. |
| Serie | Conjunto de observaciones que representamos juntas. |
| Leyenda | Relación entre colores o símbolos y sus significados. |

El objeto `Axes` no significa un único eje X o Y: contiene la zona de dibujo y sus ejes.

## 3. Cómo se organiza un programa

Primero importamos la librería, después definimos los datos, creamos figura y ejes, dibujamos, etiquetamos y finalmente guardamos y mostramos.

```python
import matplotlib.pyplot as plt

dias = [1, 2, 3]
unidades = [4, 7, 5]
fig, ax = plt.subplots(figsize=(6, 4))
ax.plot(dias, unidades, marker="o")
ax.set_title("Unidades por día")
ax.set_xlabel("Día")
ax.set_ylabel("Unidades")
fig.tight_layout()
fig.savefig("primer_grafico.png", dpi=140)
plt.show()
plt.close(fig)
```

1. `import matplotlib.pyplot as plt` carga el módulo de dibujo y le da el nombre corto `plt`.
2. `dias` y `unidades` son variables. `=` les asigna listas: valores ordenados entre corchetes.
3. `subplots()` devuelve dos objetos; `fig, ax =` guarda cada uno. `figsize=(6, 4)` indica ancho y alto en pulgadas.
4. `plot()` empareja cada día con su cantidad y une los puntos. `marker="o"` añade círculos.
5. Los métodos `set_title()`, `set_xlabel()` y `set_ylabel()` escriben el título y los nombres de los ejes.
6. `tight_layout()` ajusta los márgenes. `savefig()` guarda el resultado; `dpi` controla su resolución. Si el archivo ya existe, se sobrescribe.
7. `show()` abre la figura en un entorno gráfico. `close(fig)` libera sus recursos después de cerrarla.

El resultado son tres puntos: (1, 4), (2, 7) y (3, 5). Primero sube y después baja. Guardar una figura no modifica los datos de las listas.

## 4. Elegir el primer gráfico

| Pregunta | Lección |
|---|---|
| ¿Qué producto tiene más unidades? | [📊 Barras](📊-Matplotlib-barras.md). |
| ¿Cómo se reparte un total? | [🥧 Circular o de queso](🥧-Matplotlib-circular.md). |
| ¿Cómo cambia una cantidad con el tiempo? | [📈 Líneas](📈-Matplotlib-lineas.md). |
| ¿Dónde se concentran valores numéricos? | [📊 Histograma](📊-Matplotlib-histograma.md). |
| ¿Qué relación hay entre dos variables? | [🔵 Dispersión](🔵-Matplotlib-dispersion.md). |

## Practica

Cambia el segundo valor de `unidades` a 10. Ejecuta otra vez y comprueba que el punto del día 2 cambia a 10. Después cambia solo el título: los puntos deben conservarse.

[📑 Ver todas las lecciones de Matplotlib](📑-Graficos-con-Matplotlib.md)
