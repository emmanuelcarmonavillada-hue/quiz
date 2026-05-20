# 03 - Bitacora de depuracion

Completa esta tabla durante el desarrollo. Debes registrar minimo 8 hallazgos.

| No. | Error encontrado | Tipo de error | Archivo y linea aproximada | Como lo detecte | Solucion aplicada | Prueba realizada | Resultado |
|---:|---|---|---|---|---|---|---|
| 1 | faltaba un parentesis | sintaxis | app.js linea 34 | la consola reporto un error de sintaxis | puse el parentesis faltante | recarge la pagina | funciono correctamente |
| 2 | id del correo era email y el html usa correo | referencia | app.js linea 27 | la consola decia no puede leer propiedad value | cambie el selector a document.getElementById("correo") | volvi a enviar el formulario | funciono correctamente |
| 3 | el boton de casos de prueba no se activaba | referencia | app.js linea 6 | el evento no disparaba al hacer clic | ajuste el id a btnEjemplos | clique el boton y cargo los casos | funciono correctamente |
| 4 | el panel de mensajes no mostraba texto | referencia | app.js linea 90 | no aparecia el mensaje en pantalla | use panelMensajes en lugar de panelResultado | volvi a validar un registro | funciono correctamente |
| 5 | no se evitaba el envio del formulario | logica | app.js linea 18 | la pagina se recargaba al enviar | agregue evento.preventDefault() | probé con un registro invalido | la pagina no recargo |
| 6 | edad nota y asistencia eran textos | tipo | app.js linea 20 | comparaciones numericas no funcionaban | converti los campos con Number() | probe con valores numericos | calculo correcto |
| 7 | condicional de nota usaba && en vez de || | logica | app.js linea 44 | la validacion no rechazaba nota fuera de rango | cambie a || | probé nota -1 y 6 | se bloqueo el envio |
| 8 | la condicion de edad estaba invertida | logica | app.js linea 48 | aceptaba menores de 12 | modifique a edad < 12 | probe edad 11 | se rechazo el registro |
| 9 | asignacion en lugar de comparacion en estado | logica | app.js linea 72 | la recomendacion siempre era la misma | use === en lugar de = | probe con estado Aprobado | la recomendacion cambio bien |
| 10 | bucle de tabla recorria un indice extra | logica | app.js linea 98 | aparecia undefined en la tabla | cambie a i < registros.length | cargue registros y revise tabla | tabla correcta |

## Preguntas de cierre

1. Cual fue el error mas dificil de encontrar y por que?

Respuesta: El mas dificil fue la comparacion de estado porque no daba error en la consola y afectaba la logica final

2. Que herramienta te ayudo mas: consola, `console.log()`, lectura del codigo o pruebas manuales?

Respuesta: La consola fue la que mas ayudo porque mostro primero los errores y me guio en cada cambio

3. Que aprendiste sobre control de flujos?

Respuesta: Aprendi que if y else son utiles para validar paso a paso y para clasificar el estado del estudiante

4. Que buena practica aplicarias en tus proximos proyectos?

Respuesta: Corregir una sola cosa a la vez y documentar cada error en la bitacora
