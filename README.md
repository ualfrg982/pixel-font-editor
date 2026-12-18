# Pixel Font Editor

Editor de fuentes bitmap en el navegador. Dibujas los caracteres sobre una rejilla de píxeles y la app genera, en tiempo real, la lista de valores numéricos de cada carácter, lista para pegar en código C, C++, Arduino o cualquier otro lenguaje.

<img width="1920" height="987" alt="image" src="https://github.com/user-attachments/assets/47a496a2-57a9-41fd-97e5-694e8e40afb2" />

https://ualfrg982.github.io/pixel-font-editor/

## Características

- Rejilla de **columnas × filas de caracteres** ajustable (1 a 64 en cada eje).
- **Tamaño de carácter** ajustable (ancho y alto de 1 a 32 píxeles). Por defecto 5×7.
- Fondo en damero blanco y gris claro, y divisiones entre caracteres en **rojo**.
- Dibujo con **clic izquierdo** (pintar, en negro) y **clic derecho** (borrar). Se puede arrastrar y el trazo no deja huecos.
- Lista de caracteres a la derecha, actualizada con cada píxel.
- **Importar** una lista de caracteres desde texto.
- **Copiar** la lista al portapapeles.
- **Exportar a PNG** con escala 1x, 2x, 4x, 8x o 16x.
- Zoom del editor con deslizador y botones − y +.
- Tema claro u oscuro según el sistema.

## Uso

1. Al abrir la app aparece un diálogo para elegir las **columnas y filas** de la rejilla y el **tamaño del carácter**.
2. Dibuja sobre la rejilla. Los cambios de dimensiones se aplican automáticamente al modificar los campos de la barra superior.
3. Copia la lista del panel derecho, o exporta la imagen.

### Controles

| Acción | Cómo |
| --- | --- |
| Pintar píxel | Clic izquierdo (o arrastrar) |
| Borrar píxel | Clic derecho (o arrastrar) |
| Cambiar zoom | Deslizador, o botones − y + |
| Vaciar todo | **Limpiar** (hay que pulsarlo dos veces para confirmar) |
| Copiar la lista | **Copiar** |
| Cargar caracteres | **Importar** |
| Guardar imagen | Elegir **Escala** y pulsar **Exportar PNG** |

En pantallas táctiles solo se puede pintar, porque no existe el clic derecho.

Al cambiar las dimensiones, cada carácter conserva su contenido desde su esquina superior izquierda. Si reduces la rejilla o el tamaño del carácter, lo que queda fuera se pierde.

## Formato de salida

Los caracteres se numeran de **izquierda a derecha y de arriba a abajo, empezando por 0**. Cada carácter es una lista con un número por fila:

```
0: {10, 31, 10, 10, 31, 10, 0};
1: {0, 4, 4, 31, 4, 4, 0};
2: {4, 4, 4, 4, 4, 0, 4};
```

Cada fila se codifica como un número binario donde el **píxel de más a la izquierda es el bit más significativo**. Ejemplo para un carácter de 5 píxeles de ancho:

| Fila | Binario | Valor |
| --- | --- | --- |
| `.#.#.` | `01010` | 10 |
| `#####` | `11111` | 31 |
| `..#..` | `00100` | 4 |

El número de valores por carácter es igual a su alto, y cada valor cabe en tantos bits como ancho tenga el carácter.

## Importar

**Importar** abre un cuadro donde pegas líneas con el mismo formato que genera la app (por ejemplo, el resultado de **Copiar**).

- Solo se aceptan las líneas con el formato `N: {v1, v2, ...};` cuyo número de valores coincida con el alto del carácter y cuyos valores quepan en su ancho. El resto se ignoran y el cuadro indica cuáles.
- Se actualizan **solo los caracteres indicados**. Los demás no se tocan.
- Si un índice no cabe en la rejilla actual, se añaden filas automáticamente (hasta 64).
- Si un mismo índice aparece varias veces, prevalece la última línea.

## Exportar PNG

La imagen resultante tiene **píxeles negros sobre fondo blanco**, sin el damero ni las líneas rojas. Su tamaño es el de la rejilla completa multiplicado por la escala elegida, y el archivo se llama `fuente-<ancho>x<alto>-<escala>x.png` (por ejemplo, `fuente-5x7-4x.png`).

## Notas técnicas

- Todo el procesamiento se hace en el navegador. No se envían datos a ningún servidor ni se guardan entre sesiones, así que conviene copiar la lista o exportar antes de cerrar la página.
- El editor usa un `<canvas>` para la rejilla y la exportación.
- La descarga del PNG usa el sistema de descargas del visor donde esté publicada la página. Si abres el HTML directamente en un navegador, se usa una descarga normal.

## Limitaciones

- Máximo 64 × 64 caracteres y 32 × 32 píxeles por carácter.
- Los valores de cada fila pueden llegar a 32 bits (ancho máximo de 32 píxeles).
- No hay deshacer ni guardado automático.
