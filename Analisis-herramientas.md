## Cypress

Funcionalidad|Factor|Descripción|
|-----|----|----|
|Documentacion|Positiva|La pagina presentan muchas información y en la web hay bastantes alternativas para la solución de errores.
|Aplicación de lanzamiento de pruebas |Positiva| la interfaz grafica de lanzamiento de pruebas es muy intuitiva y permite probar el script deseado.
|Tiempo de ejecución | Positiva| los escenarios se van realizando de manera secuencial evitando
|identificación de elementos en el DOM| Negativo| al momento de identificar elementos sobre el DOM de JavaScript es propenso a no poder identificar elementos requeridos y dejándolos en undefined|
|Saltos inesperado en el Debug|Negativo| alguno escenarios It son omitidos y no se puede realizar la traza de los elemento capturados y que se desean procesar|
| Login|Negativo| Cada escenario debe realizar el proceso de login, ocurrió que la que Ghost trans muchos intentos de ingreso loqueaba el ingreso, el login debería realizado una sola vez en escenario y partir de los siguientes mantener la sesión abierta.|


## Kraken

| Funcionalidad | Factor | Descripción |
|-----|----|----|
| Aplicación de lanzamiento de pruebas | Negativo | La documentación es muy escasa , los escenarios de ejemplo son muy simples para escenarios de prueba de nivel medio y alto. |
| No cuenta con una Herramienta de depuración | Negativo | No se evidencia en la documentación un depurador. |
| Pruebas en paralelo | Negativo | Los Escenarios no se van realizado de manera secuencial si existen n de ellos se abren n ventanas de navegador , las prueba fallan por temas time out y tiempos de espera por este problema , muchos steps no encuentran los elementos requeridos y se debe colocar muchos timeouts. |
| Script de prueba modelares | Negativo | Se intento realizar múltiples scripts .feature o sets pero solo lee el primero, esta situación aumenta el problema mencionado en el punto anterior de la multiplicidad de eventos en paralelo. |
| Incompatibilidad | Negativo | presenta problema al momento de ejecutar en MAC ios por versiones de NPM|
| Versiones de paquetes decrépitos (decaded) | Negativo | Al momento de lanzar el comando npx kraken-node se lanzan varias alertas de paquetes legacy y decrépitos. |
| Login | Negativo | Al igual que Cypress no guarda la sesión y es necesario para cada escenario volver realizar el login, dando problema de multiplicidad de intento de sesión y bloqueo de cuenta.

## Resemblejs

| Funcionalidad | Factor | Descripción |
| -- | -- | -- |
| Instalación automática | Negativo | Requiere instalar otras dependencias las cuales tiene procesos extensos por lo que dificultaría la integración en un pipeline. |
| Documentación | Positivo | La documentación encontrada en línea es fácil de encontrar y entender.
| Implementación en proyecto | Positivo | Es fácil de añadir a un proyecto con pocos pasos se incluye en el npm.
| Modificar y presentar resultado | Positivo | Permite cambiar las características de html y css para la presentación del reporte. |

## BackstopJS

| Funcionalidad | Factor | Descripción |
| -- | -- | -- |
| Documentación | Negativo | La información es algo  confusa con el manejo de la herramienta ya que mencionan que  puede ser integrada con otros framework pero no hay ejercicio claro. |
| Instalación dependencias | Negativo | Requiere mayores pasos para su instalación y en algunas veces versiones de windows la instalación de esas dependencias puede fallar. |
| Presentación de resultados | Negativo | Al momento de generar el reporte indico que todas comparaciones fallaron, algo lógico dado las versiones de ghost 3 a 5 son bastante diferentes visualmente. |
| Comparación | Positivo | Permite comparar dos imágenes directamente indicando la ruta de ambas imagenes. |

