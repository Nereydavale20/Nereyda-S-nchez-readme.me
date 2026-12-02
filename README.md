# Administrador de Inventario en Python

## ¿En qué consiste?
Este programa permite llevar un control básico de los artículos de un inventario. Desde una terminal se pueden dar de alta productos, revisar la información guardada, eliminar artículos y registrar ventas. Cada producto contiene un identificador, nombre, categoría, precio y cantidad disponible.

Los registros se almacenan en `productos.txt`, de modo que la información puede recuperarse al volver a iniciar el sistema.

## Herramientas necesarias
- **Python 3:** necesario para ejecutar el código.
- **Visual Studio Code:** entorno recomendado para abrir la carpeta, editar el programa y utilizar la terminal.

El código proporcionado no requiere bibliotecas externas obligatorias.

## Preparación y ejecución
1. Guarda `A5_SistemaDeInventariosCompleto.py` dentro de una carpeta.
2. Abre esa carpeta en Visual Studio Code.
3. Comprueba que Python 3 esté instalado.
4. Abre una terminal en la carpeta del proyecto.
5. Ejecuta:

   ```bash
   python A5_SistemaDeInventariosCompleto.py
   ```

6. Escribe el número de la operación que quieras realizar cuando aparezca el menú.

## Funcionamiento del sistema
| Opción | Función | ¿Qué permite hacer? |
|---|---|---|
| 1 | Registrar productos | Capturar los datos de un artículo y guardarlo con un ID nuevo. |
| 2 | Consultar productos | Buscar por ID, por nombre o mostrar todos los registros. |
| 3 | Eliminar productos | Localizar un artículo y confirmar su eliminación. |
| 4 | Vender productos | Registrar unidades vendidas, calcular el importe y descontar existencias. |
| 5 | Salir | Terminar la ejecución del programa. |

Antes de completar una venta, el sistema comprueba que el producto exista y que tenga suficientes unidades disponibles.

### Evidencia de ejecución
La imagen muestra el menú principal del programa abierto en la terminal y las cinco operaciones disponibles.

![Menú principal del administrador de inventario](captura_menu_inventario.jpg)

## Organización de los archivos
```text
Proyecto/
├── A5_SistemaDeInventariosCompleto.py  # Código principal
├── productos.txt                      # Información de los productos
└── README.md                           # Documentación
```

Si `productos.txt` todavía no existe, el programa puede crearlo para comenzar a guardar los registros.

## Equipo de trabajo
- Rodrigo Arturo Rubio Díaz
- César Ignacio Reyes Hernández
- Viviana Madera Gutiérrez
- Héctor Oswaldo Sánchez Nava
- Gustavo Alejandro Ibarra Vega
- Nereyda Sánchez Valenzuela

## Licencia y uso
Este proyecto se realizó con fines académicos. No cuenta con una licencia de software especificada; para reutilizarlo o modificarlo fuera de la actividad escolar, se recomienda consultar primero al equipo.
