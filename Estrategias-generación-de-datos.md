## a-priori

Por medio de esta estrategia se deben tener los datos que serán usados en la herramientas previamente generados. Esta estrategia fue adecuada para el uso en Cypress y Kraken de la siguiente manera:

- *Cypress:* En la ruta `Cypress\Data` se han creado los datos para la generación de las pruebas. Estos datos fueron generados desde (Mockaroo)[https://www.mockaroo.com]. Cada funcionalidad tiene un set de datos predefinido, cada set cuenta con 1000 tuplas, de las cuales, 1 es seleccionada de manera aleatoria en la ejecución de la pruebas.

- *Kraken:* Los datos de pruebas son generados en `Kraken\properties.json`, allí se creó una tupla de datos para cada funcionalidad de manera manual. En la ejecución de las pruebas, Kraken de manera nativa tiene una integración que carga de manera automática el archivo `Kraken\properties.json` y se invoca las variables necesarias.

## (pseudo) aleatorio dinámico 

Por medio de esta estrategia los datos son generados desde una API de (Mockaroo)[https://www.mockaroo.com] durante la ejecución de la prueba, es decir, que los datos son consistentes entre pruebas dentro del mismo archivo de ejecución. Esta estrategia fue adecuada para el uso en Cypress y Kraken de la siguiente manera:

- *Cypress:* Antes de iniciar el proceso de pruebas, se hace un llamado al API por medio de la función `before`. La asignación de la tupla de pruebas se puede hacer de manera aleatorio, en donde el API retorna 100 registros y en cada prueba se selecciona 1. Tambien se puede configurar el API para que genere únicamente 1 registro y ese sea utilizado en las pruebas.

- *Kraken:* Antes de iniciar el proceso de pruebas, se hace un llamado al API en el archivo de steps `Kraken\features\web\step_definitions\step.js`. En el archivo `.feature` se utilizan anclas que se identifican con el texto `PSEUDO_` seguido por el recurso a probar. Durante la ejecución se valida si el ancla esta presente y se utiliza un valor obtenido del API.

## escenario aleatorio

Por medio de esta estrategia los datos son generados con faker durante cada escenario, es decir, que los datos no son consistentes entre pruebas y en cada ejecución hay una tupla nueva, incluso si están en el mismo archivo de pruebas. Esta estrategia fue adecuada para el uso en Cypress y Kraken de la siguiente manera:

- *Cypress:* Durante cada ejecución de una prueba `it()`, se generan los datos con faker y cada tupla tiene su propia estructura y datos. Si se desean poder hacer validaciones se debe crear una variable global y asignar con el valor que se desea compartir entre pruebas.

- *Kraken:* Se hace uso de la integración nativa que Kraken tiene con faker, en donde en la instrucción dada en `.feature` en formato Gherkins se pasa un tipo de variable a utilizar (Ejemplo: `$string_1`) y en el archivo `Kraken\features\web\step_definitions\step.js` se asocia dicha variable con faker por medio de `{kraken-string}`. Asi, cada escenario de pruebas es ejecutado con valores aleatorios que no se pueden compartir entre pruebas.


!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
POR QUITAR ----->


### pool de datos a-priori 

los creamos desde antes con mockaroo para cypress
datos manuales para kraken en el properties.json


### pool de datos (pseudo) aleatorio dinámico --> 
con la API que generamos en mockaroo, 
se genera un dato en la api y se consume (cypress y kraken)

### escenario aleatorio (online) --> 
con faker (kraken y cypress)