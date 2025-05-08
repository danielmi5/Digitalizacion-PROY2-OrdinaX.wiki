## Contenidos

- [Estructura del Proyecto](#estructura-del-proyecto)
- [Instalación](#instalación)
- [Uso](#uso)
- [Configuración](#configuración)
- [Logs](#logs)

## Estructura del Proyecto

```
src/
│
├── main.py              # Script principal que realiza la clasificación
├── config.py            # Archivo de configuración
└── registro_actividad.txt  # Archivo de logs generado automáticamente
```


## Instalación

1. Clona el repositorio o descarga directamente los archivos main.py y config.py:

```bash
git clone https://github.com/tuusuario/organizador-archivos.git
cd organizador-archivos
```

2. Asegúrate de cumplir estos requisitos: 
* Python 3.x
* Módulos estándar de Python:
  > `os`, `shutil`, `datetime`, `time`, `re`, `logging`

## Configuración

El archivo `config.py` permite personalizar todos los aspectos del script:

### Rutas y ejecución:
La ruta en la que se hace la clasificación, si quiere que se clasifique automáticamente y el tiempo en el que se ejecuta (Por defecto 24h).
```python
RUTA_ORIGEN = "prueba"
CLASIFICAR_AUTOMATICO = False
TIEMPO_ENTRE_CADA_CLASIFICACION = 86400  # 24 horas
```

### Criterios de clasificación:
El orden en el que se ejecuta la clasificación (1: Por tipo, 2: Por fecha, 3: Por patrón)
```python
ORDEN_CLASIFICACION = ["tipo", "fecha", "patron"]
```

### Clasificación por nombre (patrones):
También existe la posibilidad de añadir patrones personalizados de clasificación. La posibilidad de clasificar por nombre, colocando como clave: el nombre de la carpeta; y como valor: el nombre que debe tener el archivo. 
```python
PATRONES = {
    "msi": "msi",
    "python": "py",
}
```

### Clasificación por tipo (extensiones):
Siguiendo la misma estructura que la anterior, pero mediante extensiones.
```python
TIPOS_DE_ARCHIVOS = {
    "documentos": [".pdf", ".txt", ".docx"],
    "imagenes": [".jpg", ".png", ".gif"],
    ...
}
```

## Uso

Puedes ejecutar el script de dos maneras:

### 1. Modo manual (una sola clasificación):
Debes ejecutar manualmente el script:
Windows
```
python main.py
```
O en Linux/macOs
```bash
python3 main.py
```


### 2. Modo automático (clasifica cada cierto tiempo) desde el script:

Cambia a True la opción en `config.py` y además, también puedes cambiar cuanta diferecnia de tiempo hay entre cada ejecución, a tus preferencias.

```python
CLASIFICAR_AUTOMATICO = True
TIEMPO_ENTRE_CADA_CLASIFICACION = 86400  # En segundos - 24 horas
```

Y luego ejecuta el script.

### 3. Modo automático mediante un programador de tareas

Para realizar esto sigue la [GUIA](https://github.com/danielmi5/Digitalizacion-PROY2-OrdinaX/blob/main/GUIA.md) propuesta para diferentes sistemas operativos.

## Logs

El script genera un archivo de log en `registro_actividad.txt` con información detallada de cada ejecución:

- Archivos movidos
- Carpetas creadas
- Errores encontrados
- Tiempos y fechas


