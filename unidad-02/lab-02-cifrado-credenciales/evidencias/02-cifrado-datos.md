# Cifrado de información sensible

## Objetivo
Proteger el RFC.

## Comando o procedimiento
sql/02-cifrado-datos.sql

## Resultado obtenido
```
-- Valores ficticios, solo para laboratorio
DROP TABLE IF EXISTS clientes_protegidos;
psql:unidad-02/lab-02-cifrado-credenciales/sql/02-cifrado-datos.sql:2: NOTICE:  la tabla «clientes_protegidos» no existe, omitiendo
DROP TABLE
CREATE TABLE clientes_protegidos (
    id BIGSERIAL PRIMARY KEY,
    nombre VARCHAR(120) NOT NULL,
    rfc_cifrado BYTEA NOT NULL
);
CREATE TABLE
INSERT INTO clientes_protegidos (nombre, rfc_cifrado)
VALUES ('Ana López', pgp_sym_encrypt('LOPA900101ABC', 'CLAVE-DE-PRUEBA'));
INSERT 0 1
SELECT * FROM clientes_protegidos;
 id |  nombre   |                                                                           rfc_cifrado                                                                            
----+-----------+------------------------------------------------------------------------------------------------------------------------------------------------------------------
  1 | Ana López | \xc30d04070302034520ac4d94756875d23e017c8b386de949511d376ec7509aa335ef0c0aceb57fb74f7da1807f9195f227e7acbc82503e47480f93a24d02ea1178c8d24dd009337b34e25510b76e6e
(1 fila)

SELECT id, nombre, pgp_sym_decrypt(rfc_cifrado, 'CLAVE-DE-PRUEBA') AS rfc FROM clientes_protegidos;
 id |  nombre   |      rfc      
----+-----------+---------------
  1 | Ana López | LOPA900101ABC
(1 fila)

SELECT pgp_sym_decrypt(rfc_cifrado, 'CLAVE-INCORRECTA') FROM clientes_protegidos;
psql:unidad-02/lab-02-cifrado-credenciales/sql/02-cifrado-datos.sql:12: ERROR:  Wrong key or corrupt data
```

## Análisis
crypt() genera un hash para verificar; pgp_sym_encrypt() cifra y permite recuperar el dato con pgp_sym_decrypt().
Con una clave incorrecta PostgreSQL marca error y no muestra el dato.
Poner la clave en la consulta es riesgoso porque puede quedar en el historial, en logs, en scripts o en Git.

## Conclusión
Cifrar sirve para datos que se deben recuperar, cuidando la clave.
