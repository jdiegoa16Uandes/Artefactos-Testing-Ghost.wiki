# Estrategias

## a-priori

Por medio de esta estrategia se deben tener los datos que serán usados en la herramientas previamente generados. Esta estrategia fue adecuada para el uso en Cypress y Kraken de la siguiente manera:

 - **Cypress:** En la ruta `Cypress\Data` se han creado los datos para la generación de las pruebas. Estos datos fueron generados desde (Mockaroo)[https://www.mockaroo.com]. Cada funcionalidad tiene un set de datos predefinido, cada set cuenta con 1000 tuplas, de las cuales, 1 es seleccionada de manera aleatoria en la ejecución de la pruebas.

- **Kraken:** Los datos de pruebas son generados en `Kraken\properties.json`, allí se creó una tupla de datos para cada funcionalidad de manera manual. En la ejecución de las pruebas, Kraken de manera nativa tiene una integración que carga de manera automática el archivo `Kraken\properties.json` y se invoca las variables necesarias.

## (pseudo) aleatorio dinámico 

Por medio de esta estrategia los datos son generados desde una API de (Mockaroo)[https://www.mockaroo.com] durante la ejecución de la prueba, es decir, que los datos son consistentes entre pruebas dentro del mismo archivo de ejecución. Esta estrategia fue adecuada para el uso en Cypress y Kraken de la siguiente manera:

- **Cypress:** Antes de iniciar el proceso de pruebas, se hace un llamado al API por medio de la función `before`. La asignación de la tupla de pruebas se puede hacer de manera aleatorio, en donde el API retorna 100 registros y en cada prueba se selecciona 1. Tambien se puede configurar el API para que genere únicamente 1 registro y ese sea utilizado en las pruebas.

- **Kraken:** Antes de iniciar el proceso de pruebas, se hace un llamado al API en el archivo de steps `Kraken\features\web\step_definitions\step.js`. En el archivo `.feature` se utilizan anclas que se identifican con el texto `PSEUDO_` seguido por el recurso a probar. Durante la ejecución se valida si el ancla esta presente y se utiliza un valor obtenido del API.

## escenario aleatorio

Por medio de esta estrategia los datos son generados con faker durante cada escenario, es decir, que los datos no son consistentes entre pruebas y en cada ejecución hay una tupla nueva, incluso si están en el mismo archivo de pruebas. Esta estrategia fue adecuada para el uso en Cypress y Kraken de la siguiente manera:

- **Cypress:** Durante cada ejecución de una prueba `it()`, se generan los datos con faker y cada tupla tiene su propia estructura y datos. Si se desean poder hacer validaciones se debe crear una variable global y asignar con el valor que se desea compartir entre pruebas.

- **Kraken:** Se hace uso de la integración nativa que Kraken tiene con faker, en donde en la instrucción dada en `.feature` en formato Gherkins se pasa un tipo de variable a utilizar (Ejemplo: `$string_1`) y en el archivo `Kraken\features\web\step_definitions\step.js` se asocia dicha variable con faker por medio de `{kraken-string}`. Asi, cada escenario de pruebas es ejecutado con valores aleatorios que no se pueden compartir entre pruebas.

***

# Analisis y resultados

## Analisis de las estrategias

 - **A-priori:** Al contar con un datapool de datos con unos estructura predefinida es una estrategia util para escenario en donde ya se conoce con certeza los resultados y se quiere reforzar que las funcionalidades no hayan sido afectadas por cambios sobre la interfaz o validaciones de formularios. Una desventaja es que si el datapool no se actualiza con cierta periocidad, algunos datos podrán ser reutilizados haciendo que una prueba como _EP16_ falle al intentar registrar un correo que pudo haber sido registrado en una iteración anterior.

 - **(pseudo) aleatorio dinámico:** Es muy parecido al "a-priori" pero el datapool lo generamos en la ejecución de las pruebas haciendo un llamado al API. Esto soluciona la desventaja mencionada anteriormente sobre el uso de datos de pruebas duplicados. La desventaja que se presento es que se depende de un servicio externo (Mockaroo), si este servicio llega a presentar fallos, las pruebas fallarían y NO se podrían ejecutar.

 - **escenario aleatorio:** Puede ser la estrategia que mejor se acomode para hacer pruebas puesto que se asegura que cada escenario sea ejecutado en un "ambiente" distinto, esto quiere decir que los datos se generan en cada escenario y no son compartidos con otras pruebas.

## Resultados en Cypres y Kraken

En Cypress fue mas fácil la inclusion de las 3 estrategias puesto que uno puede crear un archivo spec con todas las pruebas y compartir datos, así mismo los datos que se generan tiene  mas libertad de ser acomodados de acuerdo a la necesidad. Por ejemplo para el _EP17 - Crear un miembro con correo electrónico duplicado_, se pudo validar que el correo registrado en _EP16 - Crear un miembro con datos básicos validos_ no pudiera ser registrado de nuevo. Esto se logro gracias a que se puede establecer una variable global que almacenara los datos de las pruebas y ser reutilizados para pruebas posteriores.

Siguiendo con los escenarios 16 y 17, en Kraken, se debió hacer uso de la estrategia escenario aleatorio en _EP16 - Crear un miembro con datos básicos validos_ y la estrategia a-priori en _EP17 - Crear un miembro con correo electrónico duplicado_. Esto se debe a que en EP16, se debe registrar un correo electrónico completamente nuevo por lo que requirió generar un correo aleatorio con Faker y asegurar que el escenario sea exitoso. Después en _EP17_ se debió especificar previamente un correo ya registrado para validar que el usuario no pueda ser registrado y el aviso de correo duplicado se mostrara.

Si bien el caso de Kraken se pudo acomodar para que el _EP17_ creara un usuario y luego volver a intentar crear el mismo usuario, nos pareció que esto implicaría duplicar el _EP16_ haciendo que cambios en las pruebas de _EP16_ se tuvieran que volver hacer en _EP17_.















# POR QUITAR ----->


### pool de datos a-priori 

los creamos desde antes con mockaroo para cypress
datos manuales para kraken en el properties.json


### pool de datos (pseudo) aleatorio dinámico --> 
con la API que generamos en mockaroo, 
se genera un dato en la api y se consume (cypress y kraken)

### escenario aleatorio (online) --> 
con faker (kraken y cypress)