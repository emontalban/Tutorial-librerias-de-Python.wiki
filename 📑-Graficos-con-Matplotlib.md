![Ilustración decorativa de tablas y datos](assets/images/Graficos-con-Matplotlib-panda.png)

<!-- catalogo-inicio -->
## Lecciones de Matplotlib

Empieza por [📖 los fundamentos desde cero](📖-Matplotlib-fundamentos). Cada enlace siguiente abre un Markdown distinto, con su gráfico real y su ejemplo completo.

| Gráfico | Qué permite estudiar |
|---|---|
| [📊 Gráfico de barras](📊-Matplotlib-barras) | Compara cantidades de categorías distintas. Una categoría es un nombre, como Leche o Pan; la altura de su barra representa un número. |
| [📊 Gráfico de barras horizontales](📊-Matplotlib-barras-horizontales) | Es una comparación por categorías con las barras extendidas de izquierda a derecha. Resulta útil para nombres largos. |
| [📊 Gráfico de barras agrupadas](📊-Matplotlib-barras-agrupadas) | Coloca varias barras una al lado de otra para comparar grupos dentro de una misma categoría. |
| [📊 Gráfico de barras apiladas](📊-Matplotlib-barras-apiladas) | Representa un total dividido en componentes. La segunda serie empieza donde termina la primera. |
| [📈 Gráfico de líneas](📈-Matplotlib-lineas) | Une observaciones ordenadas para mostrar cómo evoluciona una cantidad. El orden de los puntos tiene significado, por ejemplo días sucesivos. |
| [📊 Histograma](📊-Matplotlib-histograma) | Agrupa valores numéricos en intervalos y cuenta las observaciones de cada intervalo. Así se ve dónde se concentran los datos. |
| [🔵 Gráfico de dispersión](🔵-Matplotlib-dispersion) | Cada punto representa una observación con dos valores numéricos. Permite explorar si ambos valores tienden a aumentar o disminuir juntos. |
| [🥧 Gráfico circular o de queso](🥧-Matplotlib-circular) | Divide un círculo en sectores proporcionales a cantidades positivas. Cada sector es una parte del mismo total. |
| [📊 Diagrama de caja](📊-Matplotlib-caja) | Resume una distribución mediante mediana, cuartiles y bigotes. La mediana divide los datos ordenados en dos mitades; los cuartiles delimitan el 25 %, 50 % y 75 %. |
| [📊 Diagrama de violín](📊-Matplotlib-violin) | Representa una distribución con una silueta cuyo ancho indica densidad estimada. Densidad es concentración de valores por unidad de la escala; no es el número exacto de observaciones en un punto. |
| [📊 Gráfico de área](📊-Matplotlib-area) | Rellena la zona entre una curva y una referencia. Puede destacar el tamaño de una cantidad a lo largo de una secuencia. |
| [📊 Gráfico de área apilada](📊-Matplotlib-area-apilada) | Muestra cómo cambia un total y cómo se reparte entre componentes a lo largo de una secuencia. |
| [📊 Gráfico con barras de error](📊-Matplotlib-barras-de-error) | Añade a cada valor una extensión que representa incertidumbre o variabilidad. Hay que definir qué significa esa extensión antes de interpretar el gráfico. |
| [🗺️ Mapa de calor](🗺️-Matplotlib-mapa-de-calor) | Representa una matriz mediante colores: cada fila y columna identifican una celda y su valor determina el color. |

---

<!-- catalogo-fin -->

Matplotlib permite construir gráficos y controlar sus títulos, ejes y colores. Usaremos barras para comparar el importe total por categoría.

## 1. Instalar y ejecutar

Con el entorno virtual activado, ejecuta `python -m pip install matplotlib`. Guarda el siguiente ejemplo como `graficos.py` y ejecuta `python graficos.py`.

```python
import pandas as pd
import matplotlib.pyplot as plt

ventas = pd.read_csv("ventas_supermercado.csv")
ventas["importe"] = (ventas["cantidad"] * ventas["precio_unitario"]).round(2)
resumen = ventas.groupby("categoria", as_index=False)["importe"].sum()

fig, ax = plt.subplots(figsize=(8, 5))
ax.bar(resumen["categoria"], resumen["importe"], color="teal")
ax.set_title("Importe vendido por categoría")
ax.set_xlabel("Categoría")
ax.set_ylabel("Importe (€)")
fig.tight_layout()
fig.savefig("ventas_categorias.png", dpi=150)
plt.show()
plt.close(fig)
```

## 2. Preparar los datos

`import matplotlib.pyplot as plt` carga el módulo de creación de gráficos con el alias `plt`. Un módulo es una parte de una librería.

`read_csv()` lee el archivo; `round(2)` redondea los importes. `groupby()` reúne las categorías y `sum()` suma sus importes. El gráfico utilizará esa tabla resumida.

## 3. Crear la figura y los ejes

`plt.subplots()` devuelve dos objetos. `fig` es la figura completa, como una hoja; `ax` es la zona donde dibujamos, con sus ejes. `fig, ax =` guarda cada objeto en una variable distinta.

`figsize=(8, 5)` indica ancho y alto en pulgadas. Los paréntesis contienen una pareja de valores, llamada tupla.

`ax.bar()` dibuja barras. El primer argumento contiene las categorías del eje horizontal; el segundo, las alturas en euros. `color="teal"` elige un tono verde azulado. Cada barra representa un total, no una venta individual.

## 4. Etiquetar, guardar y mostrar

| Método o función | Para qué sirve |
|---|---|
| `ax.set_title()` | Escribe el título. |
| `ax.set_xlabel()` | Describe el eje horizontal. |
| `ax.set_ylabel()` | Describe el eje vertical e indica su unidad. |
| `fig.tight_layout()` | Ajusta los márgenes para reducir recortes de etiquetas. |
| `fig.savefig()` | Guarda una imagen; `dpi=150` define los puntos por pulgada. Sobrescribe el archivo si existe. |
| `plt.show()` | Abre el gráfico con un entorno gráfico compatible; el programa puede esperar hasta que cierres la ventana. |
| `plt.close(fig)` | Libera los recursos de esa figura. |

Guardamos antes de `show()` para no depender de cómo se cierre la ventana. Si trabajas sin interfaz gráfica, abre el PNG guardado para ver el resultado.

## Practica y comprueba

1. Cambia el título y el color de las barras.
2. Ordena `resumen` por importe antes de dibujar usando `sort_values("importe", ascending=False)`.
3. Explica qué unidad representa el eje vertical.

<details>
<summary>Ver solución y cómo probarla</summary>

Después de calcular `resumen` y antes de crear la figura, añade:

```python
resumen = resumen.sort_values("importe", ascending=False)
```

En el código del ejemplo, sustituye la línea que dibuja las barras y la que escribe el título por estas:

```python
ax.bar(resumen["categoria"], resumen["importe"], color="orange")
ax.set_title("Categorías ordenadas por importe vendido")
```

Ejecuta de nuevo el ejemplo. El resultado será:

![Solución: importe vendido por categoría, ordenado de mayor a menor y con barras naranjas](assets/graficos/Matplotlib-ventas-categorias-solucion.png)

</details>
---

Referencia: [figuras y ejes de Matplotlib](https://matplotlib.org/stable/users/explain/axes/index.html).

---

[⬅️ 💾 Exportación](💾-Exportacion-de-resultados) | [📖 Fundamentos desde cero ➡️](📖-Matplotlib-fundamentos) 
