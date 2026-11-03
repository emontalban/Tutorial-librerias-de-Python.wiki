![Un panda pinta un gráfico de barras](assets/images/Graficos-con-Matplotlib-panda.png)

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

### Resultado del ejemplo

![Gráfico de líneas con 4, 7 y 5 unidades en los días 1, 2 y 3](assets/graficos/Matplotlib-fundamentos.png)

### Cómo leer el gráfico

- **El título**, «Unidades por día», indica qué estamos representando.
- **El eje horizontal (X)** muestra los días. Los círculos están situados en los días 1, 2 y 3; las marcas intermedias que Matplotlib añade automáticamente son referencias de la escala, no observaciones nuevas.
- **El eje vertical (Y)** muestra la cantidad de unidades. Cuanto más alto está un círculo, mayor es la cantidad.
- **Los círculos** representan los pares de datos: el día 1 tiene 4 unidades; el día 2, 7; y el día 3, 5. `plot()` relaciona los elementos que ocupan la misma posición en ambas listas.
- **La línea** une las observaciones en el orden de los días y permite ver el cambio: sube de 4 a 7 y después baja de 7 a 5. El día 2 tiene el valor más alto. Los segmentos no aportan mediciones de los momentos intermedios.

`marker="o"` hace visibles los círculos. El color lo elige Matplotlib automáticamente porque no hemos indicado uno. No necesitamos una leyenda: solo hay una serie y el título y los ejes explican qué representa.

El código guarda esta misma imagen en `primer_grafico.png`. Guardar una figura no modifica los datos de las listas.

## 4. Elegir el primer gráfico

| Pregunta | Lección |
|---|---|
| ¿Qué producto tiene más unidades? | [📊 Barras](📊-Matplotlib-barras). |
| ¿Cómo se reparte un total? | [🥧 Circular o de queso](🥧-Matplotlib-circular). |
| ¿Cómo cambia una cantidad con el tiempo? | [📈 Líneas](📈-Matplotlib-lineas). |
| ¿Dónde se concentran valores numéricos? | [📊 Histograma](📊-Matplotlib-histograma). |
| ¿Qué relación hay entre dos variables? | [🔵 Dispersión](🔵-Matplotlib-dispersion). |

## Practica

Cambia el segundo valor de `unidades` a 10. Ejecuta otra vez y comprueba que el punto del día 2 cambia a 10. Después cambia solo el título: los puntos deben conservarse.

<details>
<summary>Ver solución y cómo probarla</summary>

En el código completo anterior, sustituye la lista por:

```python
unidades = [4, 10, 5]
```

Después sustituye la línea del título por:

```python
ax.set_title("Mi primer gráfico de ventas")
```

Al ejecutar el programa con ambos cambios, obtendrás:

![Solución del ejercicio: 4, 10 y 5 unidades, con el título Mi primer gráfico de ventas](assets/graficos/Matplotlib-fundamentos-ejercicio.png)

El punto del día 2 pasa de 7 a 10 unidades; los de los días 1 y 3 siguen en 4 y 5. La subida y la bajada son más pronunciadas. Matplotlib ajusta automáticamente la escala vertical para incluir el nuevo máximo de 10.

Cambiar el título solo cambia el texto de la cabecera: las coordenadas de los puntos siguen siendo `(1, 4)`, `(2, 10)` y `(3, 5)`. Al ejecutar otra vez el programa, `savefig()` sobrescribe `primer_grafico.png` con el nuevo resultado.

</details>

---

[⬅️ 📑 Índice de gráficos](📑-Graficos-con-Matplotlib) |[📊 Gráfico de barras ➡️](📊-Matplotlib-barras)


