# Conversor de Gráficos

Conversor de imágenes BMP/PNG a PNG que permite reemplazar colores específicos y ajustar el tamaño a potencias de 2 con relleno personalizado. Ideal para gráficos y sprites en proyectos que requieren control de colores y dimensiones exactas.

## Características

- Elegir la extensión de los gráficos de origen (BMP/PNG).
- Convertir todos los gráficos a PNG.
- Cambiar las carpetas de origen (`input`) y destino (`output`).
- Redimensionar imágenes a potencias de 2.
- Configurar el color de exceso al usar potencias de 2 (por defecto es transparente).
- Reemplazar varios colores simultáneamente.
- Vaciar la lista de colores a cambiar si no se desea reemplazo.

Por defecto:
- Extensión de origen: `BMP`
- Carpetas: `input` y `output` (deben existir previamente)
- No convierte a potencias de 2
- Cambia el color negro por transparente

## Requisitos

- Java JDK 18 o superior (con JRE es suficiente para ejecutar).
- Crear previamente las carpetas `input` y `output` en el directorio del proyecto.

## Uso

1. Abrir la terminal o CMD en la carpeta del proyecto.
2. Ejecutar el programa:
   ```bash
   java Conversor
   ```
3. Seguir las opciones del menú para configurar:
   - Extensión de origen
   - Directorios de entrada y salida
   - Potencias de 2 y color de exceso
   - Colores a reemplazar
4. Elegir la opción **Convertir** para procesar todas las imágenes de la carpeta de origen.

## Ejemplo de flujo

1. Agregar imágenes BMP a la carpeta `input`.
2. Ejecutar `java Conversor`.
3. Configurar los colores que quieres cambiar.
4. Seleccionar convertir.
5. Las imágenes convertidas aparecerán en la carpeta `output`.

## Fuente

El código original fue tomado del foro **GS-Zone**: [Conversor de gráficos completo](https://www.gs-zone.org/temas/conversor-de-graficos-completo.96616/)

## Nota

Este proyecto ha sido adaptado a un proyecto Java usando **JDK 18**, listo para compilar y ejecutar directamente desde la terminal.

