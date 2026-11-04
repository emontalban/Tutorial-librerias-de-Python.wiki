![Gráfico de área apilada](assets/images/Area-apilada.png)

---

## 1. Qué es y cuándo utilizarlo

Un área apilada representa la evolución de un total dividido en varios componentes. Cada franja se coloca sobre la anterior; el borde superior marca la suma de las series en cada posición.

## 2. Código completo

Si ya tienes un entorno virtual, actívalo. Para instalar Matplotlib, ejecuta en la terminal:

```bash
python -m pip install matplotlib
```

Guarda el siguiente ejemplo en un archivo llamado `Matplotlib-area-apilada.py`. Los datos están incluidos en el programa, así que no necesitas descargar un CSV.

```python
import matplotlib.pyplot as plt

dias = [1, 2, 3, 4]
efectivo = [4, 6, 5, 8]
tarjeta = [6, 5, 9, 7]
totales = [e + t for e, t in zip(efectivo, tarjeta)]

fig, ax = plt.subplots(figsize=(8, 5))

ax.stackplot(dias, efectivo, tarjeta,
             labels=["Efectivo", "Tarjeta"],
             colors=["#5D9CEC", "#F5A65B"], alpha=0.85)

# Resaltamos el total de cada día.
ax.plot(dias, totales, color="#35445A", linewidth=2,
        marker="o", markersize=6)
for dia, total in zip(dias, totales):
    ax.annotate(f"{total} €", (dia, total), xytext=(0, 8),
                textcoords="offset points", ha="center")

ax.set_title("Importes por forma de pago", fontsize=14, weight="bold")
ax.set_xlabel("Día")
ax.set_ylabel("Importe (€)")
ax.set_xticks(dias)
ax.set_ylim(0, 19)
ax.legend(loc="upper left")
ax.grid(axis="y", linestyle="--", alpha=0.25)
ax.set_axisbelow(True)

fig.tight_layout()
fig.savefig("Matplotlib-area-apilada.png", dpi=160)
plt.show()
plt.close(fig)
```

Guarda el archivo y ejecútalo desde la carpeta donde se encuentra:

```bash
python Matplotlib-area-apilada.py
```

El programa mostrará el gráfico y guardará `Matplotlib-area-apilada.png` en la carpeta actual. Si existe un archivo con ese nombre, se sobrescribirá.

## 3. Resultado y cómo leerlo

![Resultado del gráfico de área apilada](assets/graficos/Matplotlib-area-apilada.png)

Los totales son 10 €, 11 €, 14 € y 15 € en los días 1, 2, 3 y 4. Por ejemplo, en el día 3 el efectivo aporta 5 € y la tarjeta 9 €, sumando 14 €. **La altura de la franja naranja se mide desde el borde de la franja azul**, no desde cero.

## 4. Cómo funciona el código

### 4.1. Preparar los datos

`dias` contiene cuatro posiciones temporales. `efectivo` y `tarjeta` indican las cantidades de cada medio de pago. `totales = [e + t for e, t in zip(...)]` suma ambos importes posición a posición.

### 4.2. Crear la figura y personalizar el gráfico

`fig, ax = plt.subplots(figsize=(8, 5))` crea la figura (`fig`) y el área de dibujo (`ax`). `figsize` indica el ancho y el alto en pulgadas. `ax.set_title()`, `ax.set_xlabel()` y `ax.set_ylabel()` añaden los textos; `ax.grid()` dibuja una cuadrícula de referencia. `ax.set_axisbelow(True)` coloca la cuadrícula detrás de los datos.

| Elemento | Explicación |
|---|---|
| `ax.stackplot(dias, efectivo, tarjeta)` | Dibuja dos áreas una encima de la otra. |
| `labels=[...]` | Asigna los nombres utilizados por la leyenda. |
| `colors=[...]` | Define un color distinto para cada componente. |
| `alpha=0.85` | Aplica una ligera transparencia al relleno. |
| `ax.plot(dias, totales, ...)` | Resalta el borde superior del total diario. |

El primer elemento de `efectivo` (4) y el primero de `tarjeta` (6) pertenecen al día 1. `ax.legend()` utiliza los nombres indicados en `labels`. Las cantidades que se apilan deben tener la misma unidad y formar un total interpretable.

### 4.3. Guardar y mostrar el gráfico

`fig.tight_layout()` ajusta los márgenes para evitar que se recorten títulos y etiquetas. `fig.savefig(..., dpi=160)` guarda una imagen PNG con buena resolución. `plt.show()` muestra el gráfico y `plt.close(fig)` libera la figura. Guardamos antes de mostrar por compatibilidad con distintos entornos.

## 5. Practica y comprueba

**Ejercicio:** Intercambia el orden de las dos series sin modificar las listas de valores. ¿Cambian los totales?

<details>
<summary>Ver solución</summary>

Usa `ax.stackplot(dias, tarjeta, efectivo, labels=["Tarjeta", "Efectivo"], colors=["#F5A65B", "#5D9CEC"], alpha=0.85)`. La franja inferior pasa a ser Tarjeta y la superior Efectivo, pero los totales siguen siendo 10, 11, 14 y 15 €.

Vuelve a ejecutar el programa después del cambio para comprobar el resultado.

![Resultado del gráfico de área apilada](assets/graficos/Matplotlib-area-apilada-solucion.png)

</details>
 
 ---

Referencia: [documentación oficial de Matplotlib](https://matplotlib.org/stable/api/_as_gen/matplotlib.axes.Axes.stackplot.html).

---

[⬅️ 📊 Gráfico de área](📊-Matplotlib-area) | [📑 Índice de Matplotlib](📑-Graficos-con-Matplotlib) | [📊 Gráfico con barras de error ➡️](📊-Matplotlib-barras-de-error)

