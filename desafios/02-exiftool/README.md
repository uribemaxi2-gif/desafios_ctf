# Desafío 02: ExifTool — Operación Anatidae: La Huella Digital del Pato

## Introducción y objetivo

El desafío consiste en analizar los metadatos de la fotografía `20261006_143910.jpg`, que muestra tres patos en un entorno natural. El escenario plantea que el archivo podría contener información manipulada o datos que permitan identificar el dispositivo y la ubicación registrada.

La actividad se realizó en Windows. Las cuatro misiones son comparar la fecha del nombre con la fecha EXIF, identificar el equipo y los parámetros de captura, analizar la información GPS y revisar posibles rastros de edición y contenido incrustado.

## Análisis inicial

El material entregado incluye la fotografía y un PDF con las instrucciones. El nombre del archivo representa la fecha y hora `2026-10-06 14:39:10`, pero no especifica una zona horaria.

La imagen es un JPEG de `4000 × 3000` píxeles. Contiene información EXIF y XMP, incluyendo datos de cámara, coordenadas GPS, referencias a software y un comentario con una pista para construir la FLAG.

Los metadatos describen lo que está registrado en el archivo; pueden modificarse y no constituyen por sí solos una garantía de autenticidad.

## Herramientas y función

| Herramienta | Función en el desafío |
|---|---|
| ExifTool | Leer etiquetas EXIF y XMP, identificar parámetros fotográficos y consultar GPS y comentarios. |
| Terminal | Ejecutar las consultas sobre el archivo entregado. |
| Cálculo de coordenadas | Convertir grados, minutos y segundos a grados decimales, respetando los hemisferios. |

## Procedimiento técnico

Los comandos siguientes se ejecutan desde la carpeta que contiene la fotografía, con ExifTool disponible. En Windows, si el ejecutable está en esa carpeta, puede utilizarse `.\exiftool.exe` en lugar de `exiftool`.

### 1. Consultar los metadatos

```text
exiftool -a -u -G1 -s 20261006_143910.jpg
```

El parámetro `-a` permite mostrar etiquetas duplicadas; `-u` incluye etiquetas desconocidas; `-G1` identifica el grupo al que pertenecen y `-s` muestra los nombres técnicos. Esto ayuda a distinguir datos del sistema de archivos, EXIF, XMP y valores calculados por la herramienta.

### 2. Comprobar la coincidencia temporal

```text
exiftool -DateTimeOriginal -CreateDate -ModifyDate -OffsetTimeOriginal -OffsetTimeDigitized -OffsetTime 20261006_143910.jpg
```

| Campo | Valor registrado |
|---|---|
| Fecha y hora del nombre | `2026-10-06 14:39:10` |
| `DateTimeOriginal` | `2026:10:06 14:39:10` |
| `CreateDate` | `2026:10:06 14:39:10` |
| `ModifyDate` | `2026:10:06 14:39:10` |
| `OffsetTimeOriginal` | `-03:00` |
| `OffsetTimeDigitized` | `-03:00` |
| `OffsetTime` | `-03:00` |

La fecha y hora del nombre coinciden con las registradas en EXIF. La marca temporal completa de captura declarada es `2026-10-06T14:39:10-03:00`, equivalente a `2026-10-06T17:39:10Z` en UTC.

El nombre no incluye un offset, por lo que solo puede compararse directamente su fecha y hora local. La coincidencia no demuestra que esa sea la fecha física auténtica del disparo: ambas fuentes pueden modificarse. Tampoco debe confundirse `DateTimeOriginal` con las fechas del sistema de archivos, que pueden cambiar al copiar o extraer el JPEG.

### 3. Identificar el hardware y los parámetros fotográficos

```text
exiftool -Make -Model -LensModel -FNumber -ISO -ExposureTime -FocalLength -FocalLengthIn35mmFormat 20261006_143910.jpg
```

| Dato | Valor registrado |
|---|---|
| Fabricante | `samsung` |
| Modelo | `SM-S918B`, correspondiente al Samsung Galaxy S23 Ultra |
| Lente | `Samsung Galaxy S23 Ultra Rear Main Camera` |
| Apertura | `f/1.7` |
| Sensibilidad | `ISO 64` |
| Tiempo de exposición | `1/500 s` |
| Distancia focal | `6.3 mm` |
| Distancia focal equivalente a 35 mm | `23 mm` |

La apertura indica la relación de apertura del objetivo, el ISO expresa la sensibilidad configurada y el tiempo de exposición corresponde a la duración de la captura. La focal equivalente permite comparar el ángulo de visión con el de una cámara de formato de 35 mm.

### 4. Analizar la geolocalización

```text
exiftool -GPSLatitude -GPSLatitudeRef -GPSLongitude -GPSLongitudeRef 20261006_143910.jpg
exiftool -n -GPSLatitude -GPSLongitude 20261006_143910.jpg
```

La imagen contiene las siguientes coordenadas:

- Latitud: `29° 54′ 9.72″ S`.
- Longitud: `71° 15′ 7.20″ W`.

La conversión utiliza la expresión:

```text
Grados decimales = grados + minutos/60 + segundos/3600
```

Los hemisferios sur y oeste requieren signo negativo:

```text
Latitud  = -(29 + 54/60 + 9.72/3600) = -29.9027
Longitud = -(71 + 15/60 + 7.20/3600) = -71.2520
```

El punto que puede consultarse en un mapa es **`-29.9027, -71.2520`**. La opción `-n` devuelve valores numéricos; aunque ExifTool muestre `-71.252`, para la FLAG deben conservarse los cuatro decimales solicitados: `-71.2520`.

La presencia de estas etiquetas permite concluir que el archivo entregado conserva información GPS. No permite asegurar que las coordenadas sean originales de la cámara ni descartar que hayan sido añadidas o modificadas.

### 5. Revisar integridad, miniaturas y software

```text
exiftool -a -u -G1 -s -MakerNotes:All -MakerNotes -ThumbnailImage -PreviewImage -Software -XMP:All 20261006_143910.jpg
```

| Elemento consultado | Resultado |
|---|---|
| MakerNotes | No se detectaron etiquetas del fabricante de este tipo. |
| `ThumbnailImage` | No se detectó una miniatura incrustada con esta etiqueta. |
| `PreviewImage` | No se detectó una previsualización incrustada con esta etiqueta. |
| `Software` | `Adobe Photoshop 25.0 (Windows)` |
| `HistorySoftwareAgent` | `Adobe Photoshop 25.0` |
| `XMPToolkit` | `Image::ExifTool 13.59` |

Las referencias a Photoshop son indicios de procesamiento o de una historia de edición declarada en los metadatos. `XMPToolkit` también registra ExifTool como herramienta asociada a la escritura del bloque XMP.

Estos campos no permiten determinar qué cambios concretos sufrieron los píxeles, cuántas veces se comprimió la imagen o si las referencias a software fueron introducidas manualmente. La ausencia de MakerNotes y miniaturas tampoco prueba que se hayan eliminado: el archivo podría no haberlas incluido previamente.

## Pista y construcción de la FLAG

La consulta del comentario se realiza con:

```text
exiftool -UserComment 20261006_143910.jpg
```

Su contenido es:

```text
Pista: FLAG{Modelo_Latitud_Longitud_Software}. Coordenadas en decimal con 4 decimales.
```

La pista indica qué campos combinar y la precisión de las coordenadas. Tomando literalmente `Model`, las coordenadas con signo y cuatro decimales, y el valor completo de `Software`, la cadena resultante es:

```text
FLAG{SM-S918B_-29.9027_-71.2520_Adobe Photoshop 25.0 (Windows)}
```

El material no incluye un validador ni reglas adicionales para abreviar el software o reemplazar sus espacios. Esta es la construcción literal derivada de la pista; no se afirma una aceptación por un sistema de validación externo.

## Análisis del proceso

La estrategia central es consultar las etiquetas y relacionarlas con cada misión, en lugar de basarse únicamente en la apariencia de la fotografía o en el nombre del archivo.

Los puntos clave son distinguir la fecha EXIF de las fechas del sistema de archivos, aplicar el signo negativo a las coordenadas sur y oeste, conservar cuatro decimales y separar los indicios de edición de una prueba de alteración visual.

La resolución se completó en Windows sin errores, por lo que no hubo correcciones que documentar. No se utilizó inteligencia artificial durante la resolución original del desafío.

## Consideraciones éticas

El análisis se limita a la fotografía proporcionada para el laboratorio. Los metadatos pueden revelar información sensible, como una ubicación o el dispositivo utilizado, por lo que deben manejarse respetando la privacidad y el alcance autorizado de la actividad.

## Conclusión

El desafío demuestra que una fotografía puede contener información que no es visible al observarla: fecha y zona horaria, equipo fotográfico, parámetros de captura, coordenadas y referencias a programas de procesamiento.

En este archivo, la fecha del nombre coincide con la registrada en EXIF, el modelo declarado es `SM-S918B` y las coordenadas corresponden al punto `-29.9027, -71.2520`. También existen referencias a Photoshop y ExifTool, mientras que no se detectan MakerNotes, ThumbnailImage ni PreviewImage.

El aprendizaje principal es interpretar los metadatos con criterio: su presencia permite describir lo que declara el archivo y resolver la pista, pero no garantiza que los datos sean originales ni demuestra por sí sola qué modificaciones visuales se realizaron.
