### Descripción de la Interacción

En el proyecto MY RESTaurant, la interacción entre los diferentes servicios se basa en el modelo de comunicación cliente-servidor utilizando el protocolo HTTP. El flujo de datos comienza cuando el Frontend Cloud Function recibe solicitudes HTTP de los usuarios a través de la interfaz de usuario. Este servicio muestra el menú del restaurante y permite a los usuarios seleccionar opciones.

Cuando un usuario realiza una selección en el frontend, se envía una solicitud HTTP al Backend Cloud Function. Este servicio es el núcleo de la lógica de la aplicación y maneja las solicitudes del frontend. Además, integra la función de recomendación de comida y la sugerencia de hora.

El Backend Cloud Function, a su vez, realiza solicitudes HTTP a los sistemas de recomendaciones y a la Google Cloud Natural Language API para analizar el sentimiento del usuario en función de sus interacciones con la aplicación.

### Puntos de Integración y Comunicación

Los puntos de integración y comunicación entre los servicios se encuentran en las siguientes áreas:

1. **Frontend Cloud Function - Backend Cloud Function:**
   - El Frontend Cloud Function envía solicitudes HTTP al Backend Cloud Function para procesar las selecciones de los usuarios y obtener información adicional, como recomendaciones de comida y sugerencias de hora.

2. **Backend Cloud Function - Sistemas de Recomendaciones:**
   - El Backend Cloud Function realiza solicitudes HTTP a los sistemas de recomendaciones para obtener recomendaciones de comida personalizadas para los usuarios.

3. **Backend Cloud Function - Google Cloud Natural Language API:**
   - El Backend Cloud Function también realiza solicitudes HTTP a la Google Cloud Natural Language API para analizar el sentimiento del usuario en función de sus interacciones con la aplicación.

### Protocolos y Estándares Utilizados

- Para la comunicación entre el Frontend Cloud Function y el Backend Cloud Function, así como entre el Backend Cloud Function y los sistemas de recomendaciones y la Google Cloud Natural Language API, se utilizan solicitudes HTTP.
- El intercambio de datos se realiza principalmente en formato JSON, lo que garantiza la interoperabilidad entre los diferentes servicios.

Estos protocolos y estándares aseguran una comunicación eficiente y confiable entre los servicios en la arquitectura orientada a servicios del proyecto MY RESTaurant.
