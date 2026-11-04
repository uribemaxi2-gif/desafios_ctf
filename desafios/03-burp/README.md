# Desafío 03: Burp Suite — La FLAG perdida

## Introducción y objetivo

El desafío presenta un portal de archivo digital con un panel de administrador protegido por usuario y contraseña. La misión consiste en examinar el inicio de sesión mediante Burp Suite, modificar la solicitud enviada al servidor y determinar si es posible acceder a información restringida dentro del laboratorio para recuperar una bandera con formato `CTF{...}`.

La actividad se realizó en Windows. La herramienta indicada es **Burp Suite Community Edition**, utilizando principalmente su módulo **Proxy**.

## Análisis inicial

El material entregado contiene las instrucciones en DOCX y PDF, la dirección HTTP del laboratorio y tres pistas progresivas. No incluye el código fuente del servidor, una copia local de la aplicación ni el valor de la FLAG.

La dirección indicada por los compañeros es `http://desafiouls.free.nf`. El alcance de la actividad se limita a ese laboratorio y a las condiciones autorizadas por el docente.

Las instrucciones solicitan enviar un usuario aleatorio, identificar la petición POST y cambiar el valor del usuario. La última pista contiene una expresión del tipo `' OR 1=1`, lo que apunta a una posible inyección SQL en el inicio de sesión.

Esta vulnerabilidad se produce cuando la aplicación incorpora entradas del usuario directamente en una consulta SQL, sin separar los datos de las instrucciones de la consulta.

## Herramientas y función

| Herramienta o componente | Función en el desafío |
|---|---|
| Burp Suite Community Edition | Inspeccionar y modificar las solicitudes HTTP del laboratorio. |
| Proxy → Intercept | Detener una solicitud antes de que llegue al servidor y editarla. |
| Navegador integrado de Burp | Acceder al portal con el proxy ya configurado. |
| Vista Pretty | Facilitar la lectura del contenido de la petición, según la versión de Burp. |
| HTTP history | Revisar las solicitudes y respuestas que pasan por el proxy. |

## Procedimiento técnico

### 1. Abrir el portal desde Burp Suite

Iniciar Burp Suite Community Edition y abrir el navegador desde **Proxy → Open browser**. Ingresar la dirección HTTP proporcionada en el desafío.

Conviene cargar primero el formulario con la interceptación desactivada. Una vez visible el portal, activar **Intercept is on** para detener el envío del inicio de sesión, tal como indica la primera pista.

### 2. Generar una solicitud de autenticación

Completar los dos campos obligatorios del formulario con valores de prueba y enviarlo. El propósito de este primer envío es localizar la petición que contiene las credenciales.

En **Proxy → Intercept**, identificar la solicitud POST correspondiente al login y revisar su contenido. Si se interceptan otros recursos del portal, utilizar **Forward** hasta llegar al envío del formulario.

La ruta del login y los nombres exactos de sus parámetros deben leerse en esa petición: el documento no los especifica. La instrucción «cambia el USERNAME» se refiere a modificar el valor del campo de usuario, sin que ello confirme la escritura exacta del nombre del parámetro.

### 3. Revisar y modificar el usuario

En la vista **Pretty**, o en el editor de la petición disponible en la versión utilizada, localizar el valor del usuario y sustituirlo por la expresión indicada por la pista, conservando el resto de la solicitud.

Una representación con caracteres ASCII de la técnica propuesta es:

```sql
' OR 1=1-- -
```

La expresión se interpreta de la siguiente manera:

- `'` busca cerrar la cadena de texto en la que se incorporó el usuario.
- `OR 1=1` introduce una condición que siempre es verdadera.
- `-- -` busca comentar el resto de la consulta; el espacio después de los dos primeros guiones es relevante en motores que lo requieren.

El documento muestra comillas y guiones tipográficos. La representación anterior utiliza una comilla simple recta y guiones ASCII. Esta aclaración describe la sintaxis de la pista; no implica que ese haya sido un error durante la resolución.

La forma exacta en que funciona depende del motor de base de datos y de cómo la aplicación construya la consulta. El material no permite identificar esos detalles del servidor.

### 4. Comprender el efecto sobre una consulta vulnerable

Como ejemplo explicativo, una aplicación podría construir una consulta de esta forma:

```sql
SELECT * FROM usuarios
WHERE username = '<usuario>' AND password = '<clave>';
```

Si concatena directamente el usuario suministrado, la expresión anterior podría producir:

```sql
SELECT * FROM usuarios
WHERE username = '' OR 1=1-- -' AND password = '<clave>';
```

En un motor que interprete ese comentario, la condición `OR 1=1` puede hacer que la consulta devuelva registros y que la comprobación de contraseña quede comentada. Si la aplicación considera suficiente recibir un registro, podría permitir un acceso indebido.

Este SQL ilustra el mecanismo; no es código extraído del laboratorio. La consulta real y la lógica con la que el servidor selecciona una cuenta no se incluyeron en los archivos entregados.

### 5. Reenviar la petición y revisar el resultado

Utilizar **Forward** para enviar la solicitud modificada. Después, desactivar la interceptación cuando sea necesario para permitir que el navegador termine de cargar la respuesta.

La revisión se centra en si el servidor mantiene el rechazo del login o permite acceder al contenido restringido y mostrar la FLAG. Un estado HTTP 200, por sí solo, no demuestra que se haya eludido la autenticación: es necesario interpretar el contenido de la respuesta.

## Pistas del desafío

| Pista incluida en el documento | Aporte a la resolución |
|---|---|
| Activar la interceptación después de abrir la URL | Permite cargar primero el formulario y detener después el envío del login. |
| Revisar la información mediante Pretty en Proxy | Orienta hacia la lectura y modificación de los datos de la petición. |
| Expresión del tipo `' OR 1=1-- -` | Sugiere comprobar una inyección SQL basada en una condición siempre verdadera. |

La tabla describe las pistas disponibles en el material, sin atribuir un orden de uso personal que no se haya confirmado.

## Resultado y FLAG

La respuesta solicitada tiene formato `CTF{...}`. El texto `CTF{???}` que aparece en las instrucciones es un ejemplo del formato, no la bandera real.

El objetivo del procedimiento es recuperar la cadena mostrada por la aplicación tras acceder al contenido del laboratorio. El desafío se completó, pero no se recuerda el valor exacto de la bandera obtenida. El material adjunto tampoco contiene esa cadena, por lo que se deja constancia de esta limitación sin inventar una FLAG.

## Análisis del proceso

El punto central es comprender que el formulario del navegador no constituye una barrera de seguridad: los datos enviados pueden modificarse antes de que lleguen al servidor. Burp permite observar esa comunicación y probar cómo responde la aplicación ante una entrada distinta.

La técnica indicada por el reto apunta a una inyección SQL, no simplemente a la falta de cifrado de HTTP. HTTPS protegería los datos durante el transporte, pero no corregiría una consulta SQL construida de forma insegura en el servidor.

La resolución se completó en Windows sin errores, por lo que no hubo correcciones que documentar. No se utilizó inteligencia artificial durante la resolución original del desafío.

## Consideraciones éticas

La modificación de solicitudes y las pruebas de inyección deben limitarse al laboratorio autorizado. La existencia de una URL pública no autoriza a extender las pruebas a otros servicios, cuentas o datos ajenos al desafío.

En una aplicación real, la prevención requiere consultas parametrizadas y controles de autorización en el servidor. La validación de entradas puede complementar esas medidas, pero no sustituye la parametrización de las consultas.

## Conclusión

El desafío permite comprender cómo una entrada controlada por el usuario puede alterar la lógica de autenticación si la aplicación la concatena dentro de una consulta SQL. Burp Suite facilita el análisis al permitir interceptar el POST del formulario, modificar sus datos y revisar la respuesta.

El aprendizaje principal es que la seguridad del inicio de sesión depende de cómo el servidor procesa las entradas y comprueba los permisos. Separar las instrucciones SQL de los valores mediante consultas parametrizadas evita que una entrada como la sugerida por la pista se interprete como parte de la consulta.
