# Desafío 04: Gobuster — ORION-7

## Introducción y objetivo

ORION-7 representa una instalación de datos subterránea ficticia cuyo portal quedó a medio migrar. El operador K. Vidal dejó recursos que no están enlazados desde la página principal, entre ellos un respaldo con información relevante.

El objetivo es localizar tres fragmentos mediante enumeración web y construir la bandera con el formato `FLAG{fragmento1_fragmento2_fragmento3}`. La herramienta principal es **Gobuster**, complementada con el navegador, consultas HTTP y decodificación Base64.

## Análisis inicial

El laboratorio se ejecuta localmente mediante Docker y publica el portal en `http://127.0.0.1:8080`. El paquete incluye scripts de inicio y apagado, y el proyecto completo proporciona el diccionario `wordlists/common.txt` de SecLists.

La actividad propone resolver el desafío desde la interfaz HTTP. Las etapas del procedimiento no requieren inspeccionar el interior del contenedor ni abrir la imagen Docker.

Los elementos iniciales relevantes son:

- Un portal con contenido que puede revisarse desde el navegador.
- Un archivo `robots.txt` que menciona `/personal/`.
- Una nota del operador sobre una carpeta no enlazada y un respaldo olvidado.
- Una FLAG falsa en un comentario HTML: `FLAG{n0_t4n_r4p1d0}`.

El aviso de que la solución está dividida en tres partes permite cuestionar la bandera encontrada directamente en el comentario.

## Herramientas y función

| Herramienta | Función en el desafío |
|---|---|
| Docker Desktop (Windows) o Docker (Linux) | Ejecutar el servidor del laboratorio de forma local. |
| Gobuster, modo `dir` | Probar nombres de rutas y archivos a partir de un diccionario. |
| `common.txt` de SecLists | Proporcionar candidatos, incluyendo `archive`, `config`, `core` y `console`. |
| Navegador y curl | Consultar páginas, leer respuestas y enviar un User-Agent específico. |
| PowerShell o terminal Linux | Ejecutar comandos y decodificar la nota en Base64. |

## Procedimiento técnico

El laboratorio admite Windows y Linux. Los comandos parten de la carpeta raíz del proyecto, con Gobuster disponible y Docker iniciado. Los ejemplos de consultas HTTP usan `curl.exe` para Windows; en Linux se utiliza `curl` con los mismos argumentos. Los comandos de Gobuster sirven en ambos sistemas.

### 1. Iniciar el laboratorio

Ejecutar el script entregado:

En Windows:

```powershell
.\entrega\levantar.bat
```

En Linux:

```bash
sh entrega/levantar.sh
```

El script carga la imagen y publica el servicio en el puerto local `8080`. Después se accede al portal mediante el navegador.

### 2. Revisar las pistas iniciales

Consultar el archivo de exclusión de rastreadores y la ruta que menciona:

```powershell
curl.exe http://127.0.0.1:8080/robots.txt
curl.exe http://127.0.0.1:8080/personal/
```

`robots.txt` contiene:

```text
User-agent: *
Disallow: /personal/
```

La página `/personal/` explica que el operador ocultó una carpeta sin enlazarla, deshabilitó el listado de archivos y dejó un respaldo. La nota no entrega el nombre del directorio, por lo que corresponde enumerarlo.

`robots.txt` orienta a los rastreadores; no impide por sí mismo acceder a una ruta.

### 3. Enumerar directorios y recuperar el primer fragmento

```powershell
gobuster dir -u http://127.0.0.1:8080/ -w ./wordlists/common.txt
```

- `dir`: selecciona la enumeración de rutas web.
- `-u`: define la URL base del laboratorio.
- `-w`: indica el diccionario de candidatos.

La ruta `/archive` redirige hacia `/archive/` mediante una respuesta `301`. Al consultar el directorio con la barra final, el servidor responde `403`:

```powershell
curl.exe -i http://127.0.0.1:8080/archive/
```

En este laboratorio, la respuesta significa que el directorio existe, pero su contenido no se lista. La página de error personalizada incluye el primer fragmento:

```text
n4d4
```

Por tanto, un `403` no debe descartarse automáticamente como una búsqueda fallida. También puede aportar información útil. La página de error es compartida por otros directorios sin índice, pero `/archive/` permite continuar hacia el respaldo de la siguiente etapa.

### 4. Buscar archivos de respaldo dentro del directorio

Gobuster no enumera automáticamente el interior de cada carpeta descubierta. Es necesario realizar otra búsqueda usando `/archive/` como base y agregar la extensión de respaldo:

```powershell
gobuster dir -u http://127.0.0.1:8080/archive/ -w ./wordlists/common.txt -x bak
```

La opción `-x bak` añade candidatos con extensión `.bak`. De esta manera se encuentra `config.bak`, cuyo contenido puede consultarse con:

```powershell
curl.exe http://127.0.0.1:8080/archive/config.bak
```

El archivo incluye la variable `nota_operador`, cuyo valor está codificado en Base64. Que el listado de un directorio esté deshabilitado no impide necesariamente descargar archivos si se conoce su nombre.

### 5. Decodificar la nota y recuperar el segundo fragmento

En PowerShell, la decodificación del valor de `nota_operador` puede realizarse así:

```powershell
$notaBase64 = "Tm90YSBwYXJhIHF1aWVuIGhlcmVkZSBlc3RvOiBlbCBzaXN0ZW1hIGRlIGNvbnRyb2wgcXVlZG8gZW4gL2NvcmUvIHkgc29sbyByZXNwb25kZSBhbCBhZ2VudGUgZGUgbW9uaXRvcmVvLCBxdWUgc2UgaWRlbnRpZmljYSBjb21vIFNFTlRJTkVMLzIuMS4gRGVzZGUgYWZ1ZXJhIHBhcmVjZSBxdWUgbm8gZXhpc3RlLiBbZnJhZ21lbnRvIDIvMzogM3N0NF0gLUsuVi4="
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($notaBase64))
```

En Linux, la misma conversión puede realizarse desde el archivo obtenido por HTTP:

```bash
curl -fsS http://127.0.0.1:8080/archive/config.bak | sed -n 's/^nota_operador = //p' | base64 --decode
```

El texto obtenido es:

```text
Nota para quien herede esto: el sistema de control quedo en /core/ y solo responde al agente de monitoreo, que se identifica como SENTINEL/2.1. Desde afuera parece que no existe. [fragmento 2/3: 3st4] -K.V.
```

La nota entrega el segundo fragmento, `3st4`, y dos datos para continuar: la ruta `/core/` y el User-Agent `SENTINEL/2.1`.

Base64 es una codificación reversible, no un mecanismo de cifrado ni de control de acceso.

### 6. Cambiar el User-Agent y obtener el tercer fragmento

El servidor devuelve `404` para las rutas de `/core` cuando la petición no utiliza el User-Agent esperado. Por ello, esa sección no aparece en la enumeración inicial con el agente predeterminado.

La opción `-a` permite cambiar esa cabecera en Gobuster:

```powershell
gobuster dir -u http://127.0.0.1:8080/core/ -w ./wordlists/common.txt -a "SENTINEL/2.1"
```

Con esa condición se descubre `/console`. Para leer la página final debe conservarse el mismo User-Agent:

```powershell
curl.exe -A "SENTINEL/2.1" http://127.0.0.1:8080/core/console/
```

La página contiene el tercer fragmento:

```text
0cult0
```

En Gobuster se utiliza `-a`; en `curl.exe`, `-A`. Ambas opciones permiten definir el User-Agent en sus respectivas herramientas.

### 7. Armar la FLAG y finalizar

| Orden | Ubicación | Fragmento |
|---|---|---|
| 1 | Página de error 403 al consultar `/archive/` | `n4d4` |
| 2 | Nota Base64 de `/archive/config.bak` | `3st4` |
| 3 | `/core/console/` con el User-Agent indicado | `0cult0` |

Al unir los fragmentos con guiones bajos se obtiene:

```text
FLAG{n4d4_3st4_0cult0}
```

La cadena coincide con la solución incluida en el material del desafío. No debe confundirse con `FLAG{n0_t4n_r4p1d0}`, que es el señuelo del portal.

Para apagar el laboratorio al terminar:

En Windows:

```powershell
.\entrega\apagar.bat
```

En Linux:

```bash
sh entrega/apagar.sh
```

## Pistas disponibles

| Pista del material | Qué permite comprender |
|---|---|
| «Lo que no está enlazado no significa que no exista. Los robots a veces saben más.» | Revisar `robots.txt` y buscar recursos sin enlaces visibles. |
| «Las carpetas del servidor están en inglés. Prueben common.txt de SecLists.» | Elegir un diccionario adecuado. |
| «Un 403 no es un 404… gobuster no entra solo a las carpetas que encuentra.» | Leer la respuesta 403 y realizar una segunda enumeración. |
| «Los respaldos rara vez terminan en .html. Revisen -x.» | Incluir extensiones como `.bak`. |
| «Para el servidor, ustedes son lo que su User-Agent dice que son.» | Adaptar la cabecera mediante `-a`. |

Esta tabla recoge las pistas ofrecidas por los organizadores; no implica que se hayan solicitado o utilizado todas durante la resolución original.

## Análisis del proceso

El punto central es adaptar la enumeración a lo que revela cada respuesta. La primera búsqueda descubre directorios; la segunda utiliza una nueva URL base y una extensión; la tercera modifica una cabecera HTTP según la nota recuperada.

La respuesta `403`, la falta de recursividad automática y el `404` condicionado por el User-Agent son parte del diseño del reto. No deben describirse como errores personales sin que realmente hayan provocado una dificultad durante la resolución.

El desafío fue completado, aunque no se recuerda con certeza si la sesión original se realizó en Windows o Linux. No se detallan errores o correcciones específicos que no se recuerden. No se utilizó inteligencia artificial durante la resolución original del desafío.

## Consideraciones éticas

La enumeración se limita al servidor local proporcionado para la clase. Las direcciones de red que aparecen dentro del respaldo forman parte del escenario y no amplían el alcance autorizado.

En un sistema real, los respaldos sensibles no deberían estar disponibles desde la raíz pública del servidor. Los permisos deben aplicarse a los recursos, y una cabecera User-Agent no debe utilizarse como sustituto de autenticación: el cliente puede cambiarla libremente.

## Conclusión

ORION-7 demuestra que un recurso puede seguir siendo accesible aunque no tenga enlaces visibles o el servidor no permita listar su directorio. La combinación de un diccionario adecuado, la búsqueda de extensiones y el análisis de las respuestas permite avanzar de forma ordenada.

El desafío también muestra que codificar información en Base64 o exigir un User-Agent concreto no protege datos sensibles. La solución se obtiene al relacionar las pistas de las tres etapas y reunir los fragmentos en `FLAG{n4d4_3st4_0cult0}`.
