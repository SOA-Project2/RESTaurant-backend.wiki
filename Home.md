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

## Descripción de la Arquitectura
El proyecto MY RESTaurant se basa en una arquitectura orientada a servicios en Google Cloud Platform (GCP) para desarrollar un sistema de menú interactivo para un restaurante. La arquitectura consta de varios componentes principales que interactúan entre sí para proporcionar funcionalidades específicas al sistema.

### Componentes Principales:

1. **Frontend Service**: Este servicio maneja la interfaz de usuario del sistema de menú interactivo. Se implementa utilizando Google Cloud Functions para proporcionar un servicio escalable y independiente.

2. **Backend Service**: Encargado de gestionar la lógica de negocio y la base de datos del sistema. También se implementa como una Cloud Function para garantizar la escalabilidad y la independencia de servicios.

3. **Recommendation Service**: Un servicio independiente que utiliza Google Cloud Functions para ofrecer recomendaciones personalizadas de comida basadas en las preferencias del usuario y otros factores.

4. **Sentiment Analysis Service**: Utiliza la Google Cloud Natural Language API para analizar el sentimiento del usuario en función de las interacciones con la aplicación.

### Naturaleza Orientada a Servicios:

La arquitectura del proyecto se basa en el paradigma de arquitectura orientada a servicios, lo que significa que cada funcionalidad se encapsula en servicios independientes y modulares. Esto proporciona varios beneficios clave:

- **Modularidad**: Cada servicio se enfoca en una tarea específica, lo que facilita la comprensión, el mantenimiento y la escalabilidad del sistema.

- **Independencia**: Los servicios son independientes entre sí, lo que permite realizar actualizaciones y modificaciones en uno sin afectar a los otros. Además, esto facilita la integración de nuevos servicios en el futuro.

- **Escalabilidad**: Al implementar cada servicio como una Cloud Function en GCP, se garantiza una alta escalabilidad según la demanda del sistema, ya que Google Cloud Platform maneja automáticamente la asignación de recursos necesarios para cada función.

