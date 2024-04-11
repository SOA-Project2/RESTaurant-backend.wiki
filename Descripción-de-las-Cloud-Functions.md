## Frontend Cloud Function

## Backend Cloud Function

## Recomendación de Comida Cloud Function
Esta función se encarga de gestionar las solicitudes para obtener recomendaciones personalizadas de comidas basadas en los parámetros proporcionados por el usuario. Recibe parámetros de consulta (query) a través de la URL y valida si los parámetros son válidos y corresponden a comidas disponibles en el menú.

### Entrada:
- req: Objeto de solicitud HTTP que contiene los parámetros de la solicitud.
- res: Objeto de respuesta HTTP que se utilizará para enviar la respuesta al cliente.
- next: Función de middleware para pasar el control al siguiente middleware.'

### Salida Esperada:
Respuesta HTTP con un objeto JSON que contiene la recomendación de comida personalizada basada en los parámetros proporcionados por el usuario.
En caso de que los parámetros no sean válidos o no se encuentren en el menú, la función devuelve un mensaje de error con el estado HTTP correspondiente.

### Relación con Otras Funciones:
Esta función es llamada por la Backend Cloud Function para obtener información sobre la disponibilidad de horarios según la solicitud del usuario.

### Contribución al Funcionamiento General de la Aplicación:
Esta función es fundamental para proporcionar recomendaciones personalizadas de comidas a los usuarios, lo que mejora la experiencia del usuario al interactuar con la aplicación. Su implementación garantiza que los usuarios reciban recomendaciones precisas y relevantes basadas en sus preferencias. Además, forma parte de la arquitectura orientada a servicios al ser un servicio independiente y altamente escalable en Google Cloud Functions.

## Sugerencia de Hora Cloud Function
Esta función se encarga de gestionar las solicitudes para obtener recomendaciones de horarios disponibles para reservas en el restaurante. Recibe parámetros de día (day) y hora (time) a través de la URL y valida si el día y la hora proporcionados son válidos y disponibles para reservar.

### Entrada:
- req: Objeto de solicitud HTTP que contiene los parámetros de la solicitud.
- res: Objeto de respuesta HTTP que se utilizará para enviar la respuesta al cliente.
- next: Función de middleware para pasar el control al siguiente middleware.

### Salida Esperada:
Respuesta HTTP con un objeto JSON que indica si el día y la hora proporcionados están disponibles para reserva.
En caso de que el día o la hora no sean válidos o no estén disponibles, la función devuelve un mensaje de error con el estado HTTP correspondiente.

### Relación con Otras Funciones:
Esta función es llamada por la Backend Cloud Function para obtener información sobre la disponibilidad de horarios según la solicitud del usuario.

### Contribución al Funcionamiento General de la Aplicación:
Esta función es crucial para el funcionamiento general de la aplicación, ya que permite a los usuarios verificar la disponibilidad de horarios para reservas. Su implementación garantiza una experiencia de usuario más intuitiva y eficiente, al proporcionar información precisa sobre los horarios disponibles. Además, forma parte de la arquitectura orientada a servicios al ser un servicio independiente y altamente escalable en Google Cloud Functions.

## Integración con Google Cloud Natural Language API
