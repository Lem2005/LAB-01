# Análisis del escenario

## Objetivo
Identificar riesgos.

## Comando o procedimiento
Análisis del caso

## Resultado obtenido
```
Texto claro, servidor sin validar, claves en SQL y respaldos sin protección.
```

## Análisis
1. Riesgos: robo de credenciales, exposición de RFC y datos financieros, suplantación del servidor, descifrado con claves filtradas y fuga de respaldos.
2. Mecanismos: contraseña con Argon2id o bcrypt; RFC y datos financieros con cifrado y permisos; nombre y correo con control de acceso y enmascaramiento; claves en gestor de secretos; TLS con verify-full; respaldos cifrados.
3. El más crítico: las claves en archivos SQL, porque anulan el cifrado.
4. Los roles no eliminan los riesgos: no protegen un respaldo robado, el tráfico ni una clave publicada.

## Conclusión
Se necesitan varias capas de seguridad.
