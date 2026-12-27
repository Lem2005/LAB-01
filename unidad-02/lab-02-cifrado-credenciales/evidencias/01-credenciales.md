# Protección de credenciales

## Objetivo
Evitar que una contraseña pueda recuperarse.

## Comando o procedimiento
sql/01-credenciales.sql

## Resultado obtenido
```
DROP TABLE IF EXISTS usuarios_insegura, usuarios_segura;
psql:unidad-02/lab-02-cifrado-credenciales/sql/01-credenciales.sql:1: NOTICE:  la tabla «usuarios_insegura» no existe, omitiendo
psql:unidad-02/lab-02-cifrado-credenciales/sql/01-credenciales.sql:1: NOTICE:  la tabla «usuarios_segura» no existe, omitiendo
DROP TABLE
CREATE TABLE usuarios_insegura (
    id BIGSERIAL PRIMARY KEY,
    usuario VARCHAR(50) NOT NULL,
    password VARCHAR(100) NOT NULL
);
CREATE TABLE
INSERT INTO usuarios_insegura (usuario, password) VALUES ('juan', 'Password123');
INSERT 0 1
SELECT * FROM usuarios_insegura;
 id | usuario |  password   
----+---------+-------------
  1 | juan    | Password123
(1 fila)

SELECT crypt('Password123', gen_salt('bf'));
                            crypt                             
--------------------------------------------------------------
 $2a$06$028uxnb2mdIyUhAMFDcSuOOGonUKEyBorjvn91lKuWmVkg/RnKrcS
(1 fila)

SELECT crypt('Password123', gen_salt('bf'));
                            crypt                             
--------------------------------------------------------------
 $2a$06$KGNq3vO4cVVr/b1v0fTpNu/83nFK/8cQ8cZChueES.7HLfgqAqMl2
(1 fila)

CREATE TABLE usuarios_segura (
    id BIGSERIAL PRIMARY KEY,
    usuario VARCHAR(50) UNIQUE NOT NULL,
    password_hash TEXT NOT NULL
);
CREATE TABLE
INSERT INTO usuarios_segura (usuario, password_hash)
VALUES ('juan', crypt('Password123', gen_salt('bf')));
INSERT 0 1
SELECT * FROM usuarios_segura;
 id | usuario |                        password_hash                         
----+---------+--------------------------------------------------------------
  1 | juan    | $2a$06$Tgsq5LBKva.t/8TH5O1PAOki5OYa.2LDHpaWROV4QU7L3AKvdkztK
(1 fila)

SELECT usuario, password_hash = crypt('Password123', password_hash) AS correcta FROM usuarios_segura;
 usuario | correcta 
---------+----------
 juan    | t
(1 fila)

SELECT usuario, password_hash = crypt('OtraPassword', password_hash) AS correcta FROM usuarios_segura;
 usuario | correcta 
---------+----------
 juan    | f
(1 fila)

```

## Análisis
Quien lea la tabla insegura ve la contraseña y puede usarla.
Los dos hashes son distintos porque gen_salt() genera una sal aleatoria cada vez (bf indica el algoritmo, basado en Blowfish).
crypt() combina la contraseña con la sal y calcula el hash. No es cifrado reversible.
Con la contraseña correcta obtuve t y con la incorrecta f. No hace falta recuperar la original: se calcula el hash de lo escrito y se compara.
Un hash no es cifrado porque no existe una clave para revertirlo.

## Conclusión
Las contraseñas nunca deben guardarse en texto claro.
