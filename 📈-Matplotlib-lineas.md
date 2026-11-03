![Gráfico de líneas](assets/images/Gráfico-de-líneas.png)

---

## 1. Qué es y cuándo utilizarlo

Une observaciones ordenadas para mostrar cómo evoluciona una cantidad. El orden de los puntos tiene significado, por ejemplo días sucesivos.

Los datos del ejemplo están incluidos en el código. Puedes ejecutarlo directamente con Matplotlib.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Si todavía no tienes Matplotlib, abre la terminal y ejecuta:

```bash
python -m pip install matplotlib
```

Copia el siguiente código en un archivo llamado `Matplotlib-lineas.py`.

```python
import matplotlib.pyplot as plt

# Datos del gráfico.
dias = [1, 2, 3, 4, 5]
unidades = [8, 12, 10, 16, 14]

# Creamos la figura y la zona de dibujo.
fig, ax = plt.subplots(figsize=(7, 4.5))
# Dibujamos el gráfico y etiquetamos sus ejes.
ax.plot(dias, unidades, marker="o", linestyle="--", color="teal", linewidth=2)
ax.set_xlabel("Día")
ax.set_ylabel("Unidades")
ax.set_title('Gráfico de líneas')
# Ajustamos los márgenes, guardamos y mostramos el gráfico.
fig.tight_layout()
fig.savefig("Matplotlib-lineas.png", dpi=140)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecuta este comando en la terminal, desde la carpeta donde lo has guardado:

```bash
python Matplotlib-lineas.py
```

El programa guarda `Matplotlib-lineas.png` en esa carpeta. Si ya hay una imagen con ese nombre, la sustituye.

## 3. Resultado y cómo leerlo

![Gráfico de líneas: resultado del ejemplo](assets/graficos/Matplotlib-lineas.png)

El máximo observado es 16 en el día 4. Los segmentos conectan observaciones; no demuestran qué ocurrió entre ellas.

La dispersión no une los puntos: sirve para explorar relaciones sin imponer un recorrido.

## 4. Cómo funciona el código

### Los datos

`dias`, `unidades` contienen los datos de este ejemplo. Las listas se escriben entre corchetes y sus elementos se separan con comas. Los textos van entre comillas y los números sin ellas.

Las listas que se representan juntas se emparejan por posición. En las listas de grupos, cada lista interior contiene las observaciones de un grupo; en una matriz, cada lista interior representa una fila.

### La figura y el gráfico

`import matplotlib.pyplot as plt` carga el módulo de dibujo con el nombre corto `plt`. `plt.subplots(figsize=(7, 4.5))` crea `fig`, la figura completa, y `ax`, la zona donde dibujamos. El tamaño se indica en pulgadas: primero el ancho y después el alto.

| Argumento | Qué hace |
|---|---|
| `dias / unidades` | Coordenadas de cada punto, emparejadas por posición. |
| `marker="o"` | Dibuja un círculo en cada observación. |
| `linestyle="--"` | Línea discontinua; "-" produce una continua. |
| `linewidth=2` | Grosor de la línea en puntos. |



`set_title()` añade el título. Cuando aparecen, `set_xlabel()` y `set_ylabel()` ponen nombre a los ejes.

Si los días están desordenados, la línea retrocede. Ordena los datos antes de representar una evolución.

### Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para que quepan los textos. `fig.savefig()` guarda la imagen con una resolución de 140 puntos por pulgada. Guardamos antes de mostrarla para conservar el PNG al cerrar la ventana.

`plt.show()` muestra el gráfico y puede esperar hasta que cierres su ventana. `plt.close(fig)` libera los recursos de la figura cuando el programa continúa. En un entorno sin ventana gráfica, abre el PNG guardado para consultar el resultado.

## 5. Practica y comprueba

Cambia la línea a continua y los marcadores a cuadrados.

<details>
<summary>Ver solución</summary>

Sustituye la llamada que dibuja el gráfico por esta línea. Conserva las demás líneas del ejemplo.

```python
ax.plot(dias, unidades, marker="s", linestyle="-")
```

Ejecuta otra vez el programa y compara el resultado con el original. Observa los ejes, las etiquetas y los valores, además del aspecto. Si solo cambia una opción visual, las cantidades representadas se mantienen.

![Solución: Gráfico de líneas](assets/graficos/Matplotlib-lineas-solucion.png)

</details>

Referencia: [documentación oficial](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.plot.html).

---

[📊 ⬅️ Anterior](📊-Matplotlib-barras-apiladas) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📊 Siguiente ➡️](📊-Matplotlib-histograma)
