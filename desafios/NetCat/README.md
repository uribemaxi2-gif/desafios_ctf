# Desafío CTF - Netcat

## El registro perdido

El objetivo es encontrar la FLAG utilizando Netcat para conectarse a un servidor local.

### Pasos

1. Iniciar el servidor en una terminal:

```bash
python3 servidor_ctf.py --modo reto
```

2. Abrir otra terminal y buscar los puertos abiertos:

```bash
nc -nvz -w 1 127.0.0.1 4644-4648
```

3. Conectarse al puerto 4646:

```bash
nc -n -w 15 127.0.0.1 4646
```

4. Escribir AYUDA para conocer los comandos disponibles:

```
AYUDA
```

5. Utilizar INFO para encontrar el archivo disponible:

```
INFO
```

6. Leer el archivo registro.txt:

```
LEER registro.txt
```

### Puerto encontrado

4646 TCP

### FLAG obtenida

```
FLAG{consulta_el_servicio_2026}
```

### Función de Netcat

Netcat permite comprobar puertos abiertos y establecer
una conexión con un servidor para enviar y recibir datos.
