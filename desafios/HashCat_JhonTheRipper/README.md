# Desafíos CTF - John the Ripper y Hashcat

## Reto 1 - John the Ripper

El objetivo es encontrar la contraseña del archivo secreto.zip.

### Pasos

1. Extraer el hash del archivo ZIP:

```bash
zip2john secreto.zip > hash.txt
```

2. Utilizar John the Ripper con el diccionario rockyou.txt:

```bash
john --wordlist=rockyou.txt hash.txt
```

3. Como la contraseña ya estaba registrada, se mostró el resultado con:

```bash
john --show hash.txt
```

Resultado:

```
secreto.zip/nota.txt:Panda123:nota.txt:secreto.zip::secreto.zip

1 password hash cracked, 0 left
```

4. Descomprimir el archivo ZIP:

```bash
unzip secreto.zip
```

5. Ingresar la contraseña obtenida:

```
Panda123
```

6. Mostrar el contenido del archivo extraído:

```bash
cat nota.txt
```

### Resultado obtenido

```
Nota confidencial del curso de ciberseguridad.
```

---

## Reto 2 - Hashcat

El objetivo es encontrar la contraseña del hash entregado en h2.txt sin utilizar un diccionario.

### Pasos

1. Revisar el contenido del archivo:

```bash
cat h2.txt
```

2. Identificar el hash como SHA512crypt, correspondiente al modo 1800 de Hashcat.

3. Utilizar el patrón entregado en el ejercicio:

- 1 letra mayúscula.
- 5 letras minúsculas.
- 2 números.

4. Ejecutar Hashcat utilizando el patrón:

```bash
hashcat -m 1800 -a 3 h2.txt '?u?l?l?l?l?l?d?d'
```

5. Mostrar la contraseña:

```bash
hashcat -m 1800 h2.txt --show
```

### Contraseña esperada (pendiente de comprobar)

```
Zebras42
```
