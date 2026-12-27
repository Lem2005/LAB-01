# LAB-02 Cifrado, credenciales y comunicaciones seguras

## 1. Protección de credenciales
El texto claro se lee directo, el hash verifica sin recuperar y el cifrado se revierte con una clave.
## 2. Datos sensibles
Cifré el RFC de un cliente ficticio porque identifica a una persona y puede necesitar recuperarse.
## 3. TLS
Protege el tráfico entre cliente y servidor. Lo verifiqué con pg_stat_ssl y sslmode=require.
## 4. Gestión de claves
Una clave junto al script permite descifrar a quien lo obtenga.
## 5. Resultados
Hashes distintos para la misma contraseña, verificación t/f y RFC recuperado solo con la clave correcta.
## 6. Problemas encontrados
El error al usar una clave incorrecta fue el esperado.
## 7. Conclusiones
Hash, cifrado y TLS resuelven problemas distintos. En producción usaría verify-full, gestor de secretos, respaldos cifrados y privilegios mínimos.