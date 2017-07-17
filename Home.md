Observaciones sobre el proyecto en general y su infraestructura:

# Compilación
La compilación se gestiona a través de los diferentes stages de npm asociándo cada stage utilizado con tareas de webpack.

* **npm run build** : realiza la compilación en /dist de la librería **pdf-annotate.js a partir del código fuente en /src**.
* **npm run build:min** : realiza la compilación en /dist de la librería pdf-annotate.js a partir del código fuente en /src (al igual que npm build) en su **versión minificada**.
* **npm run build:index**: realiza la compilación del fichero index.js en /docs, resultado de procesar el código existente en /docs/main.js de manera que se actualice el código ejecutado en el ejemplo localizado en docs.
* **npm run start** : levanta un servidor local en localhost:8080 donde se puede localizar el sandbox y el ejemplo desplegado.
