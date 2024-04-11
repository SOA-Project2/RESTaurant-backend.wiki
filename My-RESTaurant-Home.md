El proyecto MY RESTaurant tiene como objetivo principal diseñar e implementar una arquitectura orientada a servicios en Google Cloud Platform (GCP) para desarrollar un sistema de menú interactivo para un restaurante. Este sistema utilizará las capacidades de Google Cloud Functions para crear servicios independientes y altamente escalables que formen parte de la arquitectura, integrando además la Google Cloud Natural Language API para analizar el sentimiento del usuario y mejorar la interacción con la aplicación.

## Objetivos

### Generales:

- Diseñar e implementar una arquitectura orientada a servicios en GCP para el sistema de menú interactivo.
- Utilizar Google Cloud Functions para crear servicios independientes y altamente escalables.
- Integrar Google Cloud Natural Language API para analizar el sentimiento del usuario.

### Específicos:

- Diseñar la arquitectura del proyecto, definiendo la interacción entre los diferentes servicios y componentes.
- Implementar las Cloud Functions necesarias para el frontend, backend, recomendación de comida y sugerencia de hora.
- Configurar la comunicación entre las Cloud Functions y garantizar su interoperabilidad.
- Integrar consultas al backend y utilizar Google Cloud Natural Language API para analizar el sentimiento del usuario.
- Realizar pruebas exhaustivas para verificar el correcto funcionamiento de la aplicación y su capacidad de escalabilidad.
- Documentar detalladamente la arquitectura del proyecto, incluyendo diagramas, descripciones de los servicios y la interacción entre ellos.
- Presentar los resultados del proyecto en un formato claro y comprensible, destacando los logros alcanzados y las lecciones aprendidas durante el proceso de desarrollo.

## Descripción del Problema

El problema a resolver es el desarrollo de una aplicación de menú interactivo para un restaurante, que incluya funciones para recomendación de comida y gestión de reservas. La aplicación también contará con un feedback view que utilizará Google Cloud Natural Language API para analizar el sentimiento del usuario en el campo de feedback.

## Requisitos del Proyecto

- Frontend Cloud Function: Manejar las solicitudes de los usuarios desde la interfaz de usuario, mostrando el menú del restaurante y permitiendo a los usuarios seleccionar opciones.
- Backend Cloud Function: Ser el núcleo de la lógica de la aplicación, manejando las solicitudes del frontend, procesándolas y proporcionando respuestas adecuadas. Además, integrará la función de recomendación de comida y sugerencia de hora.
- Recomendación de Comida Cloud Function: Recibir información sobre las preferencias del usuario y recomendar platos del menú del restaurante que se ajusten a esas preferencias.
- Sugerencia de Hora Cloud Function: Generar sugerencias de hora para reservas en el restaurante, teniendo en cuenta la disponibilidad y la demanda.
- Integración con Google Cloud Natural Language API: Implementar un chatbot que haga consultas al backend y utilice Google Cloud Natural Language API para analizar el sentimiento del usuario en función de sus interacciones con el bot.
