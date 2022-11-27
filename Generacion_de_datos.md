<h1 align="center">Estrategias Usadas</h1>
Para el uso de herramientas de generación de datos se realizaron 120 escenarios con ayuda de la herramienta Cypress , donde se implemento las tres estrategias de generacion de datos aleatorios como son los datos apriori, los pseudoaleatorios y los aleatorios

## Pool de datos a-priori
En la generación de datos de esta técnica generamos diferentes archivos .JSON con la ayuda de Mockaroo, para ello creamos un schema que contiene los tipos de datos que se utilizaran en las pruebas.

```INgresar IMagen tabla```

En la imagen se observa que se generaron datos de diferentes tipos.

```INgresar IMagen json```

## Pool de datos (pseudo) aleatorio dinámico
En la generación de datos de esta técnica usamos un acercamiento muy parecido a Pool de datos a-priori utilizando Mockaroo como herramienta principal, de igual forma, generamos un schema que define los tipos de datos que se utilizarán en las pruebas.

```Completar mas (MOstrar imagenes de las tblas mockaru, como se realizo para el consumop del APi, y mostrar cual es el APi que consumio)```

## Escenario Aleatorio

En la generación de datos de esta técnica utilizamos el paquete de NPM Faker.js como herramienta principal para acceder a datos aleatorios definidos en medio de la prueba, esta herramienta nos permite generar un dato a partir de las categorías que tienen predefinidas tales como números, url, email etc. Para generar el dato basta con importar la variable faker y llamar la categoría de datos que se necesita. Tal como se muestra en la importacion en Cypress

```javascript
import {faker} from '@faker-js/faker'
```

Para usar esta libreria se requirio instalar faker con el siguiente comando.
```bash
npm install @faker-js/faker --save-dev
```