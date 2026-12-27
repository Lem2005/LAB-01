# Gestión de claves

## Objetivo
Identificar el riesgo de una clave en el código.

## Comando o procedimiento
Crear, revisar y eliminar sql/ejemplo-mala-practica.sql

## Resultado obtenido
```
SELECT pgp_sym_decrypt(rfc_cifrado, 'CLAVE-DE-PRUEBA') FROM clientes_protegidos;
```

## Análisis
Si la clave fuera real y se publicara en Git, quien tenga el repositorio y los datos cifrados podría descifrarlos.
Borrarla después no basta porque queda en el historial. Habría que cambiar la clave, volver a cifrar y revisar accesos.

## Conclusión
Las claves se guardan separadas del código, en un gestor de secretos.
