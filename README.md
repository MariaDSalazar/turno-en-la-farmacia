# Turno en la Farmacia · SQL avanzado y Python

Juego educativo para Bases de Datos I. Es el turno del gerente de una farmacia y necesita respuestas de la base: quien
juega arma cada consulta con fichas, la proyecta y ve el resultado real que da SQL Server. Sigue, paso a paso, la
práctica de la semana 14 y al final descarga la base, sus consultas y un menú en Python que funcionan de verdad.

https://mariadsalazar.github.io/turno-en-la-farmacia/

## Objetivos de aprendizaje

Al terminar el juego, el estudiante:

1. Compara con `NULL` usando `IS NULL` y distingue `COUNT(*)` de `COUNT(columna)`.
2. Escribe consultas anidadas con `IN` y `ALL` (y su equivalente con `MAX`).
3. Correlaciona consultas con `EXISTS` y `NOT EXISTS`, y explica cuándo `NOT IN` es seguro.
4. Elige entre `INNER JOIN` y `LEFT JOIN` según qué filas no pueden faltar.
5. Resume con `COUNT`, `SUM`, `GROUP BY`, `HAVING` y `TOP`, y lee el mensaje 147 de SQL Server.
6. Completa un menú de consola en Python con pyodbc, con parámetros `?` y `commit`.

## Contenidos

| Escena | Pasos de la práctica | Lo que se hace |
|---|---|---|
| 1 · Arranque | 1 y 2 | Cargar la base y encontrar los medicamentos sin laboratorio |
| 2 · Ventas y precios | 3 y 4 | `IN` con las ventas de mayo y `> ALL` |
| 3 · Lo que no se vende | 5 y 6 | `NOT EXISTS`, `NOT IN` y `EXISTS` |
| 4 · El detalle | 7 | `INNER JOIN` frente a `LEFT JOIN` |
| 5 · El resumen | 8 a 11 | `GROUP BY`, `HAVING`, repetidos y el top 3 |
| 6 · El menú | 12 a 14 | Completar y probar el menú en Python |

## Dinámica

- Se entra con nombre y apellido. No hay cuentas ni contraseñas.
- Cada escena se desbloquea al resolver la anterior y da de una a tres estrellas según los errores.
- Los resultados y mensajes de error que aparecen son los que devuelve SQL Server con esa misma consulta.
- El progreso queda guardado en el navegador del equipo; se puede cerrar y seguir después.
- Duración: 30 minutos como máximo, en celular o computadora.

## Evidencia para el docente

Al terminar, el juego entrega un **certificado PNG** con el nombre, las estrellas, el tiempo y un código de verificación,
más **farmacia.sql**, **consultas.sql** y **menu_farmacia.py**. El código del certificado se comprueba en la página
`#revisar` del mismo juego con la clave que tiene el docente.

## Privacidad y seguridad

- No usa servidores, cookies, analítica ni servicios de terceros. No envía ningún dato: el nombre y el progreso quedan
  solo en el almacenamiento local del navegador.
- Política de seguridad de contenido estricta: el sitio no puede conectarse a ninguna dirección externa.
- El contenido de cada función va cifrado y solo se abre al resolver la anterior.

## Requisitos

- Un navegador actualizado (Chrome, Edge, Firefox o Safari), en computadora o celular.
- Para los archivos: SQL Server con SSMS (o T-SQL Online) y Python 3 con `pyodbc`.
- Si la red no permite abrir sitios `github.io`, el docente puede entregar el juego como un solo archivo HTML que funciona
  sin internet.

## Estructura

| Archivo | Contenido |
|---|---|
| `index.html` | Página del juego |
| `app.js` | Lógica del juego |
| `datos.js` | Contenido cifrado de las funciones y la base del caso |
| `estilos.css` | Estilos |

## Referencias

- Elmasri, R. y Navathe, S. B. (2016). *Fundamentals of Database Systems* (7.ª ed.). Pearson. Capítulo 7.
- Microsoft. *Transact-SQL reference*. Microsoft Learn.
- pyodbc. *Documentación del proyecto pyodbc*. GitHub.

## Aviso

Juego educativo, no afiliado a Microsoft. «SQL Server» es una marca de Microsoft y se menciona solo para indicar qué se
practica. El farmacia, los medicamentos, los dibujos, los sonidos y los datos de ejemplo son ficticios y propios del juego.
