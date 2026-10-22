# Preparación del proyecto 🛠️

Antes de trabajar con los datos, vamos a preparar una carpeta e instalar Pandas.

Necesitas tener Python instalado. Utilizaremos la terminal de PowerShell de Visual Studio Code.

## 1. Crear la carpeta del proyecto

Crea una carpeta llamada `tutorial_pandas` y ábrela en Visual Studio Code desde **Archivo → Abrir carpeta**.

Abre una terminal desde **Terminal → Nueva terminal**. Comprueba que estás dentro de la carpeta del proyecto.

## 2. Crear un entorno virtual

Un entorno virtual permite instalar las librerías que utiliza este proyecto de forma independiente de otros proyectos.

Ejecuta:

```powershell
python -m venv venv
```

Esto crea una carpeta llamada `venv` dentro del proyecto.

## 3. Activar el entorno virtual

En PowerShell, ejecuta:

```powershell
.\venv\Scripts\Activate.ps1
```

Cuando esté activado, aparecerá `(venv)` al principio de la línea de la terminal.

Debes activarlo cada vez que abras una nueva terminal para trabajar en el proyecto.

## 4. Instalar Pandas

Con el entorno activado, ejecuta:

```powershell
python -m pip install pandas
```

Este comando instala Pandas y las librerías que necesita para funcionar.

## 5. Crear el archivo de requisitos

Para guardar las librerías instaladas y sus versiones, ejecuta:

```powershell
python -m pip freeze > requirements.txt
```

Se creará un archivo llamado `requirements.txt`.

Si otra persona descarga el proyecto, podrá instalar sus dependencias con este comando, después de crear y activar su entorno virtual:

```powershell
python -m pip install -r requirements.txt
```

## 6. Añadir los archivos del tutorial

Guarda `ventas_supermercado.csv` en la carpeta del proyecto.

Después, crea un archivo llamado `analisis.py`, donde escribiremos nuestro código.

| Archivo o carpeta | Para qué sirve |
|---|---|
| `venv` | Contiene el entorno virtual. |
| `ventas_supermercado.csv` | Contiene los datos de las ventas. |
| `analisis.py` | Contendrá nuestro código Python. |
| `requirements.txt` | Guarda las dependencias del proyecto. |

## 7. Comprobar la instalación

Escribe en `analisis.py`:

```python
import pandas as pd

print("Pandas está instalado correctamente")
```

`import pandas as pd` carga la librería y permite utilizar el nombre corto `pd` para acceder a sus funciones.

Guarda el archivo y ejecútalo desde la terminal:

```powershell
python analisis.py
```

Si aparece el mensaje, ya podemos empezar a trabajar con el CSV.

---

[⬅️ Inicio](Home) | [Carga del archivo CSV ➡️](Carga-del-archivo-CSV)