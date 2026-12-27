# TLS

## Objetivo
Verificar que la comunicación vaya cifrada.

## Comando o procedimiento
sql/03-verificacion-tls.sql y psql con sslmode

## Resultado obtenido
```
SHOW ssl;
 ssl 
-----
 on
(1 fila)

SHOW ssl_min_protocol_version;
 ssl_min_protocol_version 
--------------------------
 TLSv1.2
(1 fila)

SHOW port;
 port 
------
 5432
(1 fila)

SHOW listen_addresses;
 listen_addresses 
------------------
 *
(1 fila)

SELECT inet_client_addr(), inet_client_port();
 inet_client_addr | inet_client_port 
------------------+------------------
 ::1              |            51547
(1 fila)

SELECT ssl, version, cipher FROM pg_stat_ssl WHERE pid = pg_backend_pid();
 ssl | version |         cipher         
-----+---------+------------------------
 t   | TLSv1.3 | TLS_AES_256_GCM_SHA384
(1 fila)
--- sslmode=require
System.Object[]
--- sslmode=disable
System.Object[]

```

## Análisis
Con sslmode=require la conexión usa TLS (versión y algoritmo en el resultado). Con sslmode=disable no.
Con TLS el tráfico va cifrado y se detectan cambios; sin TLS se podría leer en la red.
require cifra pero normalmente no verifica al servidor; verify-ca valida la autoridad certificadora; verify-full además valida el nombre.

## Conclusión
TLS protege datos en tránsito. En producción usaría verify-full con un certificado de una CA confiable.
