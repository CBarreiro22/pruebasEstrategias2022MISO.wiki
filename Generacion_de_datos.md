<h1 align="center">Estrategias Usadas</h1>
Para el uso de herramientas de generación de datos se realizaron 120 escenarios con ayuda de la herramienta Cypress , donde se implemento las tres estrategias de generacion de datos aleatorios como son los datos apriori, los pseudoaleatorios y los aleatorios

## Pool de datos a-priori
En la generación de datos de esta técnica generamos diferentes archivos .JSON con la ayuda de Mockaroo, para ello creamos un schema que contiene los tipos de datos que se utilizaran en las pruebas.

<img width="1180" alt="Captura de pantalla 2022-11-27 a la(s) 9 52 07 p m" src="https://user-images.githubusercontent.com/111303095/204181346-203fc3d6-05df-4eb0-adcc-ff4e23504ad1.png">


En la imagen se observa que se generaron datos de diferentes tipos.

```INgresar IMagen json```

## Pool de datos (pseudo) aleatorio dinámico
En la generación de datos de esta técnica usamos un acercamiento muy parecido a Pool de datos a-priori utilizando Mockaroo como herramienta principal, de igual forma, generamos un schema que define los tipos de datos que se utilizarán en las pruebas.

Se configuró el siguiente esquema en mockaro. 
![image](https://user-images.githubusercontent.com/111364928/204161841-dcd3694c-8fed-44c8-a5b1-6ea0bea957f9.png)

posteriormente se configuró un API para que se invocará durante la prueba.
sample test.
```
https://api.mockaroo.com/api/a1e06630?count=2&key=dcedeee0
```

ejemplo:
```json
[
    {
        "id": 1,
        "first_name": "La verne",
        "last_name": "Yegorkov",
        "email": "lyegorkov0@wikispaces.com",
        "gender": "Female",
        "ip_address": "8.32.84.232",
        "test_data": "Occlusion of Right Lacrimal Duct with Intraluminal Device, Via Natural or Artificial Opening Endoscopic"
    },
    {
        "id": 2,
        "first_name": "Angy",
        "last_name": "McCully",
        "email": "amccully1@goo.gl",
        "gender": "Genderfluid",
        "ip_address": "224.162.3.225",
        "test_data": "Drainage of Cisterna Chyli, Percutaneous Endoscopic Approach, Diagnostic"
    }
]
```
## Escenario Aleatorio

En la generación de datos de esta técnica utilizamos el paquete de NPM Faker.js como herramienta principal para acceder a datos aleatorios definidos en medio de la prueba, esta herramienta nos permite generar un dato a partir de las categorías que tienen predefinidas tales como números, url, email etc. Para generar el dato basta con importar la variable faker y llamar la categoría de datos que se necesita. Tal como se muestra en la importacion en Cypress

```javascript
import {faker} from '@faker-js/faker'
```

Para usar esta libreria se requirio instalar faker con el siguiente comando.
```bash
npm install @faker-js/faker --save-dev
```