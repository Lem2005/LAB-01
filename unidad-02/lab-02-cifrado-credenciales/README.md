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
## 8. Preguntas de reflexión

**1. ¿Por qué una contraseña no debe almacenarse como texto claro?**
Porque quien lea la tabla o un respaldo la obtiene de inmediato.

**2. ¿Por qué un hash no es equivalente a un cifrado?**
El cifrado se revierte con la clave; el hash no está hecho para revertirse.

**3. ¿Por qué el cifrado de una columna no sustituye al control de acceso?**
Porque quien tenga permisos y la clave puede leer el dato, y sin control de acceso también se podría modificar o borrar.

**4. ¿Por qué TLS no sustituye a los mecanismos de autorización de PostgreSQL?**
TLS protege la comunicación, pero no decide qué puede hacer cada usuario.

**5. ¿Qué ocurriría si una organización pierde una clave de cifrado?**
No podría recuperar los datos cifrados, salvo que tenga un respaldo de la clave.

**6. ¿Qué ocurriría si una clave se publica accidentalmente en un repositorio?**
Queda comprometida: hay que cambiarla, volver a cifrar los datos y revisar los accesos. Borrar el archivo no basta por el historial.

**7. ¿Por qué un repositorio privado no es un almacén de secretos?**
Porque varias personas pueden tener acceso, se puede clonar y conserva el historial.

**8. ¿Qué diferencia hay entre proteger datos almacenados y en transmisión?**
En reposo se protege lo guardado en disco o respaldos; en tránsito, lo que viaja por la red.

**9. ¿Por qué la gestión de claves es tan importante como el algoritmo?**
Porque un buen algoritmo no sirve si alguien no autorizado tiene la clave.

**10. ¿Qué mecanismo adicional implementarías para proteger los respaldos?**
Cifrar los respaldos, guardar la clave aparte, limitar el acceso y probar la restauración.