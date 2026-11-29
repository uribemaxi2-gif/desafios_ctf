# Desafíos CTF - CyberChef

## Desafío 1 - El mensaje interceptado

Cadena entregada:

```
BA4DBTkhOyBxMB0hKnEkHS92MTZxMD8=
```

### Pasos

1. Pegar la cadena en el Input de CyberChef.
2. Utilizar From Base64 para decodificar el mensaje.
3. Agregar la operación XOR.
4. Colocar la clave B en formato UTF8.
5. En el Output se muestra la FLAG.

### FLAG obtenida

```
FLAG{cyb3r_ch3f_m4st3r}
```

---

## Desafío 2 - La clave interceptada

Cadena entregada:

```
SEpCS3ttMWkzbDNzM19xNGp2M3B9
```

### Pasos

1. Pegar la cadena en el Input de CyberChef.
2. Utilizar From Base64.
3. Agregar Vigenère Decode.
4. Ingresar la clave CYBER entregada en el ejercicio.
5. En el Output se muestra la FLAG.

### FLAG obtenida

```
FLAG{v1g3n3r3_m4st3r}
```

---

## Desafío 3 - Transmisión multicapa

Cadena entregada:

```
44516B4B416A416F50696B2F64425170667A78344E78517466795967646A6B34
```

### Pasos

1. Pegar la cadena en el Input de CyberChef.
2. Utilizar From Hex para quitar la primera capa.
3. Agregar From Base64 para quitar la segunda capa.
4. Agregar la operación XOR.
5. Ingresar la clave KE en formato UTF8.
6. En el Output se muestra la FLAG.

### FLAG obtenida

```
FLAG{mult1_l4y3r_h4ck3r}
```
