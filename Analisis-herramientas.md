## Cypress

Funcionalidad|Factor|Descripción|
|-----|----|----|
|Documentacion|Positiva|La pagina presentan muchas información y en la web hay bastantes alternativas para la solucion de errores.
|Aplicación de lanzamiento de pruebas |Positiva| la intefaz grafica de lanzamiento de pruebas es muy intuitiva y permite probar el script deseado.
|Tiempo de ejecucion | Postiva| los escenarios se van realizando de manera secuencial evitando
|identificación de elementos en el DOM| Negativo| al momento de identificar elementos sobre el DOM de javascript es propenso a no poder identificar elementos requeridos y dejandolos en undefined|
|Saltos inesperado en el Debug|Negativo| alguno escenarios It son omitidos y no se puede realizar la traza de los elemento capturados y que se desean procesar|
| Login|Negativo| Cada escenario debe realizar el proceso de login , ocurrió que la que Ghost trans muchos intentos de ingreso loqueaba el ingreso, el login debería realizado una sola vez en escenario y partir de los siguientes mantener la sesión abierta.|


## Kraken

Funcionalidad|Factor|Descripción|
|-----|----|----|
|Aplicación de lanzamiento de pruebas |Negativo| La documentación es muy escasa , los escenarios de ejemplo son muy simples para escenarios de prueba de nivel medio y alto.
|No cuenta con una Herramienta de depuración |Negativa| No se evidencia en la documentación un depurador.
|Pruebas en paralelo | Negativo| Los Escenarios no se van realizado de manera secuencial si existen n de ellos se abren n ventanas de navegador , las prueba fallan por temas time out y tiempos de espera por este problema , muchos steps no encuentran los elmentos requeridos y se debe coloar muchos timeouts.|
|Script de prueba modelares|Negativo| Se intento realizar múltiples scripts .feature o scets pero solo lee el primero , esta situación aumenta el problema mencionado en el punto anterior de la multiplicidad de eventos en paralelo|
| incompatibilidad|Negativo| presenta problema al momento de ejecutar en MAC ios por versiones de NPM|
|versiones de paquetes decrepitos (decaded)|Negativo|Al momento de lanzar el comando npx kraken-node se lanzan varias alertas de paquetes legacy y decrepitos
|Login|Negativa| Al igual que Cypress no guarda la sesion y es necesario para cada escenario volver realizar el login, dando problema de multiplicidad de intento de sesion y bloqueo de cuenta.

## Resemblejs

Funcionalidad|Factor|Descripción|
|-----|----|----|
|Documentacion|Positiva|La pagina presentan muchas información y en la web hay bastantes alternativas para la solucion de errores.
|Aplicación de lanzamiento de pruebas |Positiva| la intefaz grafica de lanzamiento de pruebas es muy intuitiva y permite probar el script deseado.
|Tiempo de ejecucion | Postiva| los escenarios se van realizando de manera secuencial evitando
|identificación de elementos en el DOM| Negativo| al momento de identificar elementos sobre el DOM de javascript es propenso a no poder identificar elementos requeridos y dejandolos en undefined|
|Saltos inesperado en el Debug|Negativo| alguno escenarios It son omitidos y no se puede realizar la traza de los elemento capturados y que se desean procesar|
| Login|Negativo| Cada escenario debe realizar el proceso de login , ocurrió que la que Ghost trans muchos intentos de ingreso loqueaba el ingreso, el login debería realizado una sola vez en escenario y partir de los siguientes mantener la sesión abierta.|


## Backstop

Funcionalidad|Factor|Descripción|
|-----|----|----|
|Documentacion|Positiva|La pagina presentan muchas información y en la web hay bastantes alternativas para la solucion de errores.
|Aplicación de lanzamiento de pruebas |Positiva| la intefaz grafica de lanzamiento de pruebas es muy intuitiva y permite probar el script deseado.
|Tiempo de ejecucion | Postiva| los escenarios se van realizando de manera secuencial evitando
|identificación de elementos en el DOM| Negativo| al momento de identificar elementos sobre el DOM de javascript es propenso a no poder identificar elementos requeridos y dejandolos en undefined|
|Saltos inesperado en el Debug|Negativo| alguno escenarios It son omitidos y no se puede realizar la traza de los elemento capturados y que se desean procesar|
| Login|Negativo| Cada escenario debe realizar el proceso de login , ocurrió que la que Ghost trans muchos intentos de ingreso loqueaba el ingreso, el login debería realizado una sola vez en escenario y partir de los siguientes mantener la sesión abierta.|

