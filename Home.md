# 🏠 Tutorial de Pandas, Matplotlib, Seaborn y Streamlit

![Python para explorar datos: Del archivo a tu primera aplicación](assets/images/Home.svg)
---

Esta wiki es un libro de introducción al análisis y la visualización de datos con Python. Sus capítulos explican los conceptos paso a paso, acompañados de ejemplos de código, resultados comentados y ejercicios con solución.

El recorrido comienza con Pandas para comprender y transformar tablas, continúa con Matplotlib y Seaborn para representar los datos y termina con una introducción a las aplicaciones interactivas con Streamlit.

## ¿Qué aprenderemos?

- Leer un archivo CSV.
- Consultar filas, columnas y tipos de datos.
- Detectar valores vacíos y registros duplicados.
- Seleccionar y filtrar datos.
- Crear columnas nuevas.
- Ordenar y agrupar las ventas.
- Guardar los resultados en un archivo CSV.
- Comprender y elegir gráficos con Matplotlib y Seaborn.
- Interpretar las representaciones de los datos.
- Entender cómo se construye una aplicación sencilla con Streamlit.

## Índice

Los capítulos siguen un orden progresivo. Lee primero las bases de Pandas y después continúa con la visualización y las aplicaciones interactivas.

1. [🛠️ Preparación del proyecto](🛠️-Preparacion-del-proyecto.md).
2. [📂 Carga del archivo CSV](📂-Carga-del-archivo-CSV.md).
3. [🔎 Exploración de los datos](🔎-Exploracion-de-los-datos.md).
4. [🧹 Limpieza de los datos](🧹-limpieza_de_Datos.md).
5. [🔍 Selección y filtrado](🔍-Seleccion-y-filtrado.md).
6. [🧮 Creación de columnas](🧮-Creacion-de-columnas.md).
7. [📊 Análisis de las ventas](📊-Analisis-de-las-ventas.md).
8. [💾 Exportación de resultados](💾-Exportacion-de-resultados.md).
9. [📑 Gráficos con Matplotlib](📑-Graficos-con-Matplotlib.md).
10. [📑 Gráficos con Seaborn](📑-Graficos-con-Seaborn.md).
11. [🖥️ Primera aplicación con Streamlit](🖥️-Primera-app-con-Streamlit.md).

---

![Python para explorar datos: Del archivo a tu primera aplicación](assets/images/Home-panda.png)

--- 

## Antes de empezar: vocabulario mínimo

No necesitas conocer estas librerías. Te conviene saber escribir y ejecutar un archivo Python; iremos explicando la sintaxis que utilicemos.

| Concepto | Significado |
|---|---|
| Librería | Conjunto de herramientas que instalamos para resolver tareas. Pandas trabaja con tablas; Matplotlib dibuja gráficos; Seaborn facilita gráficos estadísticos; Streamlit crea aplicaciones para el navegador. |
| Variable | Nombre que guarda un valor: `cantidad = 2`. |
| Texto | Contenido entre comillas: `"Leche"`. |
| Función | Operación que llamamos con paréntesis: `print("Hola")`. |
| Método | Operación asociada a un objeto: `df.head()` obtiene filas de esa tabla. |
| Argumento | Valor que damos a una función o método: el `3` de `head(3)`. |
| Atributo | Información de un objeto, consultada sin paréntesis: `df.shape`. |
| Comentario | Texto que empieza por `#`; Python no lo ejecuta. |

## Cómo leer este libro

Sigue el índice en orden durante la primera lectura. Los ejemplos muestran cómo aplicar cada concepto y los resultados comentados ayudan a comprender qué hace el código.

En los capítulos de gráficos, empieza por los fundamentos de cada librería. Después, estudia los distintos tipos de representación, sus parámetros y los criterios para elegirlos. Los ejercicios con solución permiten repasar lo aprendido y explorar pequeñas variaciones de los ejemplos.

[🛠️ Preparación del proyecto ➡️](🛠️-Preparacion-del-proyecto.md)
