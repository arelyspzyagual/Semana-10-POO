# Restaurante App - Semana 10

**Estudiante:** Pezo Yagual Arelys Dayana  
**Segundo Trimestre - Parcial II**  
**Programación Orientada a Objetos**

Proyecto académico en Python para practicar Programación Orientada a Objetos, manejo de archivos, control de excepciones y persistencia de datos en formato JSON.

La aplicación administra productos y usuarios de un restaurante. En esta semana se incorpora la persistencia de productos mediante un archivo JSON, de modo que la información se conserve entre ejecuciones.

## Descripción del sistema

`restaurante_app` permite:

- Registrar, buscar, actualizar, eliminar y listar productos.
- Registrar, buscar, actualizar, eliminar y listar usuarios (solo en memoria).
- Guardar automáticamente los productos en un archivo JSON cada vez que se registra, actualiza o elimina un producto.
- Cargar los productos almacenados al iniciar la aplicación y reconstruirlos como objetos `Producto`.

El sistema mantiene una arquitectura modular y trabaja siempre con objetos, no con diccionarios durante la ejecución.


## Estructura del proyecto

restaurante_app/
├── datos/
│   └── productos.json
├── modelos/
│   ├── init.py
│   ├── producto.py
│   └── usuario.py
├── servicios/
│   ├── init.py
│   ├── archivo_servicio.py
│   └── restaurante.py
├── main.py
└── README.md

## Responsabilidades

- **modelos/producto.py**: contiene la clase `Producto`, sus validaciones y el método `convertir_a_diccionario()` para serializar a JSON.
- **modelos/usuario.py**: contiene la clase `Usuario` y sus validaciones. Los usuarios permanecen solo en memoria durante esta semana.
- **servicios/restaurante.py**: administra las colecciones de productos y usuarios (registro, búsqueda, actualización, eliminación y listado).
- **servicios/archivo_servicio.py**: centraliza la lectura y escritura de `datos/productos.json` usando `json.load()` y `json.dump()`.
- **main.py**: punto de entrada. Carga los productos al iniciar, coordina el menú por consola y solicita el guardado después de operaciones que modifican productos.

---

## Funcionamiento de productos.json

El archivo `datos/productos.json` es el medio de persistencia de los productos.

- Al iniciar el programa se lee el archivo.
- Cada registro válido se reconstruye como un objeto `Producto`.
- Cuando se registra, actualiza o elimina un producto correctamente, la colección completa se vuelve a guardar.
- El formato utilizado es una lista de diccionarios.

Durante la ejecución el programa sigue trabajando con objetos `Producto`. El archivo JSON solo se usa para guardar y recuperar la información.

---

## Flujo de carga

1. `main.py` crea `ArchivoServicio`.
2. Se intenta leer `datos/productos.json`.
3. `json.load()` recupera la información.
4. Se valida la estructura.
5. Cada registro válido se convierte en `Producto(...)`.
6. Los objetos se entregan al servicio `Restaurante`.
7. El menú trabaja normalmente con objetos `Producto`.

---

## Flujo de guardado

1. El usuario registra, actualiza o elimina un producto.
2. `main.py` solicita la operación al servicio `Restaurante`.
3. `Restaurante` modifica la colección en memoria.
4. Los objetos `Producto` se convierten a diccionarios.
5. `ArchivoServicio` utiliza `json.dump()`.
6. Se actualiza `datos/productos.json`.

---

## Manejo de excepciones

- **FileNotFoundError**: si el archivo no existe, se inicia con colección vacía.
- **json.JSONDecodeError**: se informa y se inicia con colección vacía.
- **PermissionError**: se informa cuando no hay permisos de lectura o escritura.
- **KeyError**: se omiten registros incompletos al reconstruir productos.
- **ValueError**: se mantiene para las validaciones de `Producto` (código, nombre, precio, categoría).

No se utilizan capturas genéricas ni `except: pass`.

---

## Menú de opciones

1. Registrar producto  
2. Buscar producto  
3. Actualizar producto  
4. Eliminar producto  
5. Listar productos  
6. Registrar usuario  
7. Buscar usuario  
8. Actualizar usuario  
9. Eliminar usuario  
10. Listar usuarios  
0. Salir

---

## Instrucciones de ejecución

1. Abrir la terminal en la carpeta `restaurante_app`.
2. Ejecutar el comando:
```bash
python main.py


## Comprobación de persistencia

Ejecutar main.py.
Registrar uno o más productos.
Verificar que datos/productos.json contenga la información.
Cerrar el programa.
Ejecutar nuevamente main.py.
Listar o buscar los productos.
Confirmar que se recuperaron.
Actualizar o eliminar un producto.
Reiniciar y comprobar que el cambio se conservó.


## Notas

Solo se persisten productos. Los usuarios permanecen en memoria.
Se utiliza el módulo estándar json, with open() y codificación UTF-8.
La arquitectura modular (modelos / servicios / main) se mantiene.
No se utilizan bases de datos ni interfaces gráficas.


## Reflexión

Aprendí la importancia de la persistencia de datos. Antes, toda la información de los productos se perdía al cerrar el programa. Ahora, al utilizar un archivo JSON, los datos se guardan y se pueden recuperar al volver a ejecutar la aplicación.
También comprendí mejor el manejo de excepciones. Controlar errores específicos como FileNotFoundError, JSONDecodeError y PermissionError permite que el programa no se detenga de forma abrupta cuando ocurre un problema con el archivo.
Otro punto importante fue entender que el archivo JSON solo es un medio de almacenamiento. Durante la ejecución el sistema sigue trabajando con objetos Producto, lo que mantiene la arquitectura orientada a objetos.
Esta práctica me ayudó a reforzar la organización modular del proyecto y a ver cómo se integran las clases, los servicios y el punto de entrada (main.py) para lograr un sistema más completo y funcional.
text