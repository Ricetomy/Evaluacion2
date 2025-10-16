# Evaluación 2 - Geolocalización y Rutas con GraphHopper

Este proyecto en Python fue desarrollado como parte de la **Evaluación 2**. Permite al usuario ingresar una ubicación de origen y una de destino, y luego muestra la distancia, el tiempo estimado del recorrido y una lista de instrucciones paso a paso en **español** utilizando la API de **GraphHopper**.

--
## Requisitos del sistema 
-Python3
-Conexion a internet
-Clave API gratuita de (https://graphhopper.com/)

---

## Instalacion de dependencias
antes de ejecutar el programa, asegurese de tener instalado el modulo 'requests'. Puedes instalarlo ejecutando el siguiente comando en tu terminal o consola:

pip install requests


## Como ejecutar el script 
1. abre tu terminal o consola
2. Navega a la carpeta donde esta guardado el archivo 'prueba2terminado.py'.
3. ejecute el script con el siguiente comando:

python3 prueba2terminado.py

## Instrucciones de uso 

-El programa te pedira que ingreses un **tipo de vehiculo** ('car', 'bike', 'foot').
-Luego deberas ingresar la **ubicacion de origen** y la  **ubicacion de destino**.
-Se mostraran:
  - Las coordenas geograficasa obtenidas por el geocodificacion.
  - la distancia total del recorrido  (en km y millas).
  - Las  **Instrucciones paso a paso en español**
    
Para salir del programa en cualquier monento, puedes escribir 's' o 'salir'

---
## API utilizada 
- [GraphHopper Routing & Geocoding API](https://graphhopper.com/)

---

## Autores 
  -Tomas Arros
  -Rodolofo Hernandez
