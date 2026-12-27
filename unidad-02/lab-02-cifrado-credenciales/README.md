# LAB-02 Cifrado, credenciales y comunicaciones seguras

## 1. Introducción
Los permisos no bastan: hay que proteger contraseñas, datos, conexiones y claves.
## 2. Protección de credenciales
El texto claro se lee directo, el hash verifica sin recuperar y el cifrado se revierte con una clave.
## 3. Datos sensibles
Cifré el RFC de un cliente ficticio porque identifica a una persona y puede necesitar recuperarse.
## 4. TLS
Protege el tráfico entre cliente y servidor. Lo verifiqué con pg_stat_ssl y sslmode=require.
## 5. Gestión de claves
Una clave junto al script permite descifrar a quien lo obtenga.
## 6. Resultados
Hashes distintos para la misma contraseña, verificación t/f y RFC recuperado solo con la clave correcta.
## 7. Problemas encontrados
El error al usar una clave incorrecta fue el esperado.
## 8. Conclusiones
Hash, cifrado y TLS resuelven problemas distintos. En producción usaría verify-full, gestor de secretos, respaldos cifrados y privilegios mínimos.

## Reflexión
1. Porque quien lea la tabla obtiene la contraseña.
2. El cifrado se revierte con la clave; el hash no está hecho para revertirse.
3. Porque quien tenga permisos y la clave puede leer el dato.
4. TLS protege el camino, pero no decide qué puede hacer cada usuario.
5. No podría recuperar los datos sin un respaldo de la clave.
6. Queda comprometida: se cambia, se vuelve a cifrar y se revisan accesos.
7. Porque varias personas acceden, se puede clonar y guarda historial.
8. En reposo protejo lo almacenado; en tránsito, lo que se envía.
9. Porque el algoritmo no sirve si alguien tiene la clave.
10. Cifrar respaldos, guardar la clave aparte, limitar acceso y probar la restauración.

## Verificación final
- Las contraseñas se protegen con derivación de claves, no con cifrado.
- Enmascarar oculta al mostrar, seudonimizar sustituye por un identificador y cifrar vuelve ilegible sin clave.
- TLS protege datos en tránsito.
- En producción la clave va en un gestor de secretos o KMS.
- No se suben contraseñas ni claves reales a GitLab, aunque sea privado.