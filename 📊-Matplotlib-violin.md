![Diagrama de violín (violinplot)](assets/images/Diagrama-de-violin.png)

---

## 1. Qué es y cuándo utilizarlo

Un diagrama de violín representa la distribución de valores mediante una silueta simétrica. Las partes más anchas indican zonas con mayor densidad estimada. Sirve para comparar formas de distribuciones, aunque con pocas observaciones puede resultar engañoso.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Guarda el siguiente ejemplo en un archivo llamado `Matplotlib-violin.py`. Los datos están incluidos en el programa, así que no necesitas descargar un CSV.

```python
import matplotlib.pyplot as plt

grupo_a = [2, 3, 4, 4, 5, 6, 8, 9]
grupo_b = [4, 5, 5, 6, 7, 8, 10, 12]

fig, ax = plt.subplots(figsize=(8, 5))

resultado = ax.violinplot([grupo_a, grupo_b],
                          showmedians=True, showextrema=True)

# Coloreamos cada violín de forma independiente.
for cuerpo, color in zip(resultado["bodies"], ["#9FC5ED", "#F6B6A4"]):
    cuerpo.set_facecolor(color)
    cuerpo.set_edgecolor("#4C586B")
    cuerpo.set_alpha(0.85)

# Personalizamos la mediana y las marcas de los extremos.
for clave in ["cmedians", "cmins", "cmaxes", "cbars"]:
    resultado[clave].set_color("#374151")
    resultado[clave].set_linewidth(1.6)

# Ponemos las etiquetas de los grupos debajo de los violines.
ax.set_xticks([1, 2])
ax.set_xticklabels(["Grupo A", "Grupo B"])
ax.set_title("Distribución de importes por grupo", fontsize=14, weight="bold")
ax.set_ylabel("Importe (€)")
ax.grid(axis="y", alpha=0.25, linestyle="--")
ax.set_axisbelow(True)

fig.tight_layout()
fig.savefig("Matplotlib-violin.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la carpeta donde se encuentra:

```bash
python Matplotlib-violin.py
```

El programa mostrará el gráfico y guardará `Matplotlib-violin.png` en la carpeta actual. Si existe un archivo con ese nombre, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del diagrama de violín (violinplot)](assets/graficos/Matplotlib-violin.png)

El **Grupo A** contiene valores entre **2 y 9 €** y tiene una **mediana de 4,5 €**. El **Grupo B** contiene valores entre **4 y 12 €** y tiene una **mediana de 6,5 €**. Cada grupo tiene ocho observaciones.

En el gráfico original se distinguen tres elementos:

- **La silueta coloreada:** su anchura representa la densidad *estimada* de los datos. Las zonas más anchas sugieren una mayor concentración de valores, no un número exacto de observaciones.
- **La línea horizontal interior:** indica la **mediana**. Es 4,5 € en el Grupo A y 6,5 € en el Grupo B.
- **Las líneas de los extremos:** indican el **mínimo y el máximo** y una línea vertical los conecta. En el Grupo A están en 2 y 9 €; en el Grupo B, en 4 y 12 €.

La forma de los violines depende del método de suavizado de la densidad. Como aquí solo hay ocho datos por grupo, conviene interpretarla con cautela.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

`grupo_a` y `grupo_b` son dos distribuciones independientes. Cada lista produce una silueta. No se comparan los elementos por posición como si fueran parejas.

### 4.2. Crear la figura y personalizar el gráfico

`fig, ax = plt.subplots(figsize=(8, 5))` crea la figura (`fig`) y el área de dibujo (`ax`). `figsize` indica el ancho y el alto en pulgadas. `ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` añaden los textos; `ax.grid()` dibuja una cuadrícula de referencia. `ax.set_axisbelow(True)` coloca la cuadrícula detrás de los datos.

| Elemento | Explicación |
|---|---|
| `ax.violinplot([grupo_a, grupo_b])` | Genera un violín para cada grupo. |
| `showmedians=True` | Añade una línea horizontal en la mediana. |
| `showextrema=True` | Muestra las marcas de mínimo, máximo y su conexión. |
| `resultado["bodies"]` | Contiene las formas de los violines, que podemos colorear por separado. |
| `zip(resultado["bodies"], colores)` | Recorre a la vez los violines y sus colores: al primero le asigna azul y al segundo coral. |
| `set_facecolor()` y `set_edgecolor()` | Establecen el color del relleno y del borde de cada violín. |
| `set_alpha(0.85)` | Define la opacidad del relleno: 0 es transparente y 1 es completamente opaco. |
| `resultado["cmedians"]` | Permite personalizar la línea de las medianas, porque hemos activado `showmedians=True`. |
| `resultado["cmins"]`, `resultado["cmaxes"]` y `resultado["cbars"]` | Permiten personalizar los mínimos, los máximos y su línea de unión. Solo se crean si `showextrema=True`. |
| `bw_method` (opcional) | Permite controlar el suavizado de la densidad estimada. |

Un violín se construye a partir de una estimación suavizada de densidad, no uniendo directamente las observaciones. Con muestras de solo ocho valores, pequeñas ondulaciones no son evidencia sólida de varios grupos internos. Un diagrama de caja se centra en cuartiles; el violín añade una aproximación de la forma.

### 4.3. Diferencia entre mostrar u ocultar los extremos

Con `showextrema=True`, Matplotlib añade las marcas del mínimo y el máximo y una línea vertical que las une. Con `showextrema=False`, **desaparecen esas marcas y la línea vertical**, pero se mantienen la silueta y la mediana si usamos `showmedians=True`.

Es importante distinguir las líneas estadísticas de la **forma del violín**: aunque ocultemos los extremos, la silueta seguirá llegando hasta las zonas de los valores más bajos y altos. Por eso ambos gráficos se parecen mucho a primera vista.

### 4.4. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que se recorten títulos y etiquetas. `fig.savefig(..., dpi=160)` guarda una imagen PNG con buena resolución. `plt.show()` muestra el gráfico y `plt.close(fig)` libera la figura. Guardamos antes de mostrar por compatibilidad con distintos entornos.

## 5. Practica y comprueba

**Ejercicio:** Modifica el gráfico original para **ocultar las marcas de los valores mínimos y máximos**, manteniendo los colores de los violines y la línea horizontal de las medianas.

**Pista:** Cambia `showextrema=True` por `showextrema=False`. Además, las claves `"cmins"`, `"cmaxes"` y `"cbars"` ya no estarán disponibles: no intentes utilizarlas al personalizar el gráfico.

<details>
<summary>Ver solución completa</summary>

```python
import matplotlib.pyplot as plt

# Datos de los dos grupos.
grupo_a = [2, 3, 4, 4, 5, 6, 8, 9]
grupo_b = [4, 5, 5, 6, 7, 8, 10, 12]

# Creamos la figura y la zona de dibujo.
fig, ax = plt.subplots(figsize=(8, 5))

# Mostramos las medianas, pero ocultamos los extremos.
resultado = ax.violinplot(
    [grupo_a, grupo_b],
    showmedians=True,
    showextrema=False
)

# Coloreamos cada violín de forma independiente.
colores = ["#9FC5ED", "#F6B6A4"]
for cuerpo, color in zip(resultado["bodies"], colores):
    cuerpo.set_facecolor(color)
    cuerpo.set_edgecolor("#4C586B")
    cuerpo.set_alpha(0.85)

# Solo personalizamos las medianas: ya no existen las marcas de los extremos.
resultado["cmedians"].set_color("#374151")
resultado["cmedians"].set_linewidth(2)

# Etiquetas y formato.
ax.set_xticks([1, 2])
ax.set_xticklabels(["Grupo A", "Grupo B"])
ax.set_title("Distribución de importes por grupo", fontsize=14, weight="bold")
ax.set_ylabel("Importe (€)")
ax.grid(axis="y", alpha=0.25, linestyle="--")
ax.set_axisbelow(True)

# Guardamos con un nombre diferente para no confundirlo con el original.
fig.tight_layout()
fig.savefig("Matplotlib-violin-sin-extremos.png", dpi=160)
plt.show()
plt.close(fig)
```

![Diagrama de violín sin líneas de extremos](assets/graficos/Matplotlib-violin-sin-extremos.png)

**¿Qué ha cambiado?** Desaparecen las dos marcas horizontales de los valores extremos y la línea vertical que las une. **No cambia** la forma de los violines, sus colores ni la línea horizontal que representa la mediana.

| Elemento | Gráfico original | Solución |
|---|---|---|
| Mediana (`showmedians=True`) | Visible | Visible |
| Extremos (`showextrema`) | `True`: visibles | `False`: ocultos |
| Silueta y colores | Se mantienen | Se mantienen |

Si ves las líneas de los extremos en la solución, comprueba que has ejecutado el código completo y abre `Matplotlib-violin-sin-extremos.png`, no la imagen anterior.

</details>

---

Referencia: [documentación oficial de Matplotlib](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.violinplot.html).

---

[⬅️ 📊 Diagrama de caja](📊-Matplotlib-caja) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📊 Gráfico de área ➡️](📊-Matplotlib-area)


