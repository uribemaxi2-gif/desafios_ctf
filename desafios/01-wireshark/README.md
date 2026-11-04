# Desafío 01: análisis de un inicio de sesión HTTP con Wireshark

## Introducción y objetivo

El desafío consiste en analizar un inicio de sesión que utiliza HTTP mediante Wireshark. Su objetivo es identificar las direcciones IP de origen y destino, aislar la solicitud de autenticación y reconocer el usuario y la contraseña transmitidos.

La actividad se realizó en Windows utilizando el servidor Python entregado por los compañeros y las credenciales incluidas en el ZIP: usuario `admin` y contraseña `admin123`.

## Análisis inicial

El material entregado contiene una imagen con las instrucciones y el archivo `Codigo_levantar_http_local.py`, que implementa un formulario de inicio de sesión.

El servidor utiliza la dirección `127.0.0.1` y el puerto `8090`. El formulario envía una solicitud `POST` a la ruta `/login`, con los campos `usuario` y `password`.

La característica central del desafío es el uso de HTTP sin cifrado. Aunque el campo de contraseña del navegador oculta los caracteres en pantalla, el contenido del formulario se transmite de forma legible.

## Herramientas y función

| Herramienta | Función en el desafío |
|---|---|
| Windows | Sistema operativo utilizado para desarrollar la actividad. |
| Python | Ejecutar el servidor HTTP proporcionado. |
| Navegador web | Acceder al formulario y enviar las credenciales del laboratorio. |
| Wireshark | Analizar el tráfico y localizar los datos enviados en el inicio de sesión. |

## Procedimiento técnico

### 1. Ejecutar el servidor

El archivo `Codigo_levantar_http_local.py` inicia el servicio local. En Windows, una forma de ejecutarlo desde la carpeta que lo contiene, si se dispone del lanzador de Python, es:

```powershell
py -3 Codigo_levantar_http_local.py
```

El formulario queda disponible en la dirección HTTP `127.0.0.1:8090`.

### 2. Seleccionar la interfaz correspondiente

Como el servidor y el navegador se ejecutan en el mismo equipo y se comunican mediante `127.0.0.1`, el tráfico corresponde a la interfaz de loopback. En Windows, Wireshark permite acceder a ella mediante el adaptador de loopback de Npcap.

Esta elección permite observar la comunicación local del laboratorio, que no necesita pasar por la tarjeta Wi-Fi o Ethernet.

### 3. Enviar las credenciales

Con el análisis de tráfico iniciado, ingresar al formulario y enviar el usuario `admin` y la contraseña `admin123`, proporcionados por el código del desafío. Para esos valores, el servidor muestra el mensaje `Acceso concedido`.

### 4. Aislar la solicitud de autenticación

El siguiente filtro de visualización permite limitar los paquetes al puerto del laboratorio:

```text
tcp.port == 8090
```

Para identificar específicamente el envío del formulario, se puede utilizar:

```text
tcp.port == 8090 && http.request.method == "POST" && http.request.uri == "/login"
```

El primer filtro delimita la comunicación con el servidor; el segundo selecciona la petición de inicio de sesión cuando Wireshark reconoce el protocolo HTTP.

### 5. Interpretar el contenido

En la solicitud seleccionada, los detalles de IPv4 permiten identificar las direcciones de origen y destino. El contenido HTTP permite revisar los campos enviados por el formulario. Otra opción es utilizar **Follow → TCP Stream** para examinar la conversación.

Con las credenciales del laboratorio, el cuerpo del formulario es:

```text
usuario=admin&password=admin123
```

Esto explica por qué HTTP permite recuperar el usuario y la contraseña a partir del tráfico: no cifra los datos transmitidos.

## Respuestas del desafío

| Elemento | Respuesta para el servidor local entregado |
|---|---|
| IP de origen de la solicitud | `127.0.0.1` |
| IP de destino de la solicitud | `127.0.0.1` |
| Puerto del servidor | `8090` |
| Método y ruta del login | `POST /login` |
| Usuario proporcionado | `admin` |
| Contraseña proporcionada | `admin123` |

Las dos direcciones IP coinciden porque la comunicación ocurre dentro del mismo equipo. Los extremos de la conexión se distinguen por sus puertos: el servidor utiliza `8090` y el cliente utiliza un puerto dinámico.

El enunciado llama «tesoro» a las credenciales recuperadas y no define una FLAG independiente ni un formato `FLAG{...}`. Por tanto, el objetivo consiste en identificar el usuario y la contraseña del inicio de sesión.

## Aciertos, errores y pistas

El desafío fue completado en Windows con las credenciales suministradas en el ZIP. No se presentaron errores durante su resolución, por lo que no hubo correcciones que documentar.

El acierto principal fue completar el análisis del inicio de sesión solicitado. Técnicamente, la selección del tráfico local y la identificación del POST permiten relacionar el formulario con los datos transmitidos.

No se recuerda el contenido de la pista, por lo que no se describe ni se le atribuye un aporte específico a la resolución.

No se utilizó inteligencia artificial durante la resolución original del desafío.

## Consideraciones éticas

La actividad se limita al servidor de laboratorio proporcionado y a sus credenciales de demostración. Estas técnicas deben utilizarse exclusivamente en entornos autorizados, respetando la privacidad y evitando analizar tráfico de otras personas sin permiso.

## Conclusión

El desafío permite comprender que ocultar una contraseña en el formulario no protege su transmisión. Cuando se utiliza HTTP, los campos del inicio de sesión pueden leerse al analizar el tráfico correspondiente.

También permite distinguir las direcciones IP de los puertos y comprender el funcionamiento de loopback: dos aplicaciones del mismo equipo pueden comunicarse utilizando `127.0.0.1` sin recurrir a una red externa.

La principal medida de protección frente a esta exposición es utilizar HTTPS con certificados válidos, de modo que la comunicación entre el navegador y el servidor esté cifrada.
