
## 1. Qué es y cuándo utilizarlo

![Gráfico de barras con las unidades de Leche, Pan y Fruta](assets/images/Grafico-de-barras.png)

Un gráfico de barras sirve para **comparar cantidades entre categorías**. En este ejemplo, cada producto tiene su propia barra y la altura indica cuántas unidades hay.

| Producto | Unidades |
|---|---:|
| Leche | 12 |
| Pan | 8 |
| Fruta | 15 |

Los datos del ejemplo están incluidos en el código. Puedes ejecutarlo directamente con Matplotlib.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Si todavía no tienes Matplotlib, abre la terminal y ejecuta este comando.

```bash
python -m pip install matplotlib
```

Copia el siguiente código en un archivo llamado `Matplotlib-barras.py`.

```python
import matplotlib.pyplot as plt

# Datos del gráfico. Cada producto se empareja con su cantidad.
productos = ["Leche", "Pan", "Fruta"]
unidades = [12, 8, 15]

# Creamos la figura y la zona de dibujo.
fig, ax = plt.subplots(figsize=(7, 4.5))

# Dibujamos una barra por producto.
ax.bar(productos, unidades, width=0.6, color="teal")

# Añadimos el título y las etiquetas de los ejes.
ax.set_title("Gráfico de barras")
ax.set_xlabel("Producto")
ax.set_ylabel("Unidades")

# Ajustamos los márgenes, guardamos la imagen y mostramos el gráfico.
fig.tight_layout()
fig.savefig("Matplotlib-barras.png", dpi=140)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecuta este comando en la terminal, desde la carpeta donde lo has guardado.

```bash
python Matplotlib-barras.py
```

El programa guarda `Matplotlib-barras.png` en esa carpeta. Si ya hay una imagen con ese nombre, la sustituye.

## 3. Resultado y cómo leerlo

![Gráfico de barras con las unidades de Leche, Pan y Fruta](assets/graficos/Matplotlib-barras.png)

En el eje horizontal aparecen los productos y en el vertical, las unidades. **Fruta tiene la barra más alta**, con 15 unidades. Le siguen Leche, con 12, y Pan, con 8. El eje vertical empieza en cero para que la altura de cada barra sea proporcional a su cantidad.

## 4. Cómo funciona el código

### Los datos

`productos` y `unidades` son listas. Python las escribe entre corchetes y separa sus elementos con comas. Los nombres van entre comillas porque son texto. Las cantidades van sin comillas porque son números.

Matplotlib empareja los elementos **por posición**. `Leche` va con `12`, `Pan` con `8` y `Fruta` con `15`. Al añadir un producto, añade también su cantidad en la posición correspondiente.

### La figura y las barras

`plt.subplots(figsize=(7, 4.5))` crea `fig`, que es la figura completa, y `ax`, que es la zona donde dibujamos el gráfico. El tamaño de la figura se indica en pulgadas, primero el ancho y después el alto.

La línea que dibuja las barras es `ax.bar(productos, unidades, width=0.6, color="teal")`.

| Argumento | Qué hace |
|---|---|
| `productos` | Coloca los nombres en el eje horizontal. |
| `unidades` | Determina la altura de cada barra. |
| `width=0.6` | Define la anchura de las barras. |
| `color="teal"` | Pinta las barras de verde azulado. |

`set_title()` añade el título. `set_xlabel()` y `set_ylabel()` ponen nombre a los ejes.

### Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para que quepan los textos. 
`fig.savefig()` guarda la imagen con una resolución de 140 puntos por pulgada. 
`plt.show()` muestra el gráfico.  
`plt.close(fig)` cierra la figura cuando el programa continúa.

## 5. Practica y comprueba

Cambia la anchura de las barras a `0.9` y su color a `"orange"`. Ejecuta el programa otra vez. ¿Qué cambia en el gráfico? ¿Cuántas unidades sigue representando cada barra?

<details>
<summary>Ver solución</summary>

Sustituye la línea que empieza por `ax.bar()` por esta.

```python
ax.bar(productos, unidades, width=0.9, color="orange")
```

Las barras son más anchas y de color naranja. Sus alturas siguen siendo 12, 8 y 15 porque las cantidades vienen de la lista `unidades`.

![Solución: gráfico de barras naranja con anchura 0.9](assets/graficos/Matplotlib-barras-solucion.png)

</details>

## 6. Para seguir aprendiendo

- [📖 Fundamentos de Matplotlib](📖-Matplotlib-fundamentos) para repasar cómo se organizan la figura y los ejes.
- [Documentación de `ax.bar()`](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.bar.html) para consultar más opciones del gráfico.


--- 

[⬅️ Anterior](📖-Matplotlib-fundamentos.md) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib.md) | [ Siguiente ➡️](📊-Matplotlib-barras-horizontales.md)