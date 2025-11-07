# 📚 Proyecto: Administrador de Biblioteca Personal (CLI)

## Descripción del Proyecto
Este proyecto es una aplicación de línea de comandos (CLI) desarrollada en Python que permite a los usuarios gestionar su biblioteca personal. La aplicación utiliza **SQLite** como motor de base de datos para almacenar y persistir la información de los libros, practicando las operaciones CRUD (Crear, Leer, Actualizar, Borrar).

## 🚀 Requisitos Funcionales
La aplicación ofrece las siguientes funcionalidades clave a través de un menú interactivo:
1.  **Agregar Nuevo Libro**: Registra título, autor, género y estado de lectura (Leído/No leído).
2.  **Ver Listado de Libros**: Muestra todos los registros de la base de datos en formato de tabla.
3.  **Buscar Libros**: Permite filtrar registros por título, autor o género.
4.  **Actualizar Información**: Modifica cualquier campo de un libro existente, identificado por su ID.
5.  **Eliminar Libro**: Borra un registro de la base de datos.
6.  **Salir**: Cierra la aplicación de manera segura.

## ⚙️ Estructura Técnica
* **Lenguaje**: Python 3
* **Base de Datos**: SQLite (utilizando la biblioteca estándar `sqlite3`).
* **Diseño**: El código está modularizado. La lógica de la base de datos se maneja dentro de la clase `LibroDB`, mientras que la lógica de la interfaz de usuario se mantiene en funciones separadas dentro del script principal.

## 💻 Instrucciones de Ejecución

### 1. Requisitos Previos
Necesitas tener Python 3 instalado en tu sistema.

### 2. Guardar el Código
Guarda el código anterior en un archivo llamado `biblioteca_cli.py`.

### 3. Ejecutar la Aplicación
Abre tu terminal o símbolo del sistema, navega hasta el directorio donde guardaste el archivo y ejecuta el siguiente comando:

```bash
python biblioteca_cli.py
