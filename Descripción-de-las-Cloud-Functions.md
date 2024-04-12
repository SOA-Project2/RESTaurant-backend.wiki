## Frontend Cloud Function
Esta función en la nube se encarga de manejar las solicitudes de los usuarios desde la interfaz de usuario de una aplicación web. Su funciones principales son mostrar el menú del restaurante y permitir a los usuarios seleccionar opciones, darle al usuario recomendaciones según su selección de menú. Permite que los usuarios consultar por disponibilidad de reservaciones, además de propocionar un espacio para mandar retroalimentación. Utiliza la biblioteca Next.js para manejar el enrutamiento y la renderización del lado del servidor, lo que proporciona una experiencia de usuario más rápida y receptiva. 
## Backend Cloud Function
Esta función es el núcleo de la lógica de la aplicación. Se encargar de manejar las solicitudes del frontend, procesarlas y proporcionar respuestas
adecuadas. Se encarga de realizar el manejo de errores y la integración de las demás funciones. Por lo que sea crea un API RESTful que proporciona la obtención de recomendaciones de menú, sugerencias de hora, envío y recuperación de retroalimentación, y acceso al menú del restaurante. La aplicación está configurada para permitir solicitudes CORS desde http://localhost:5555/, lo que facilita el desarrollo y la integración con clientes web. Con el fin de mantener un código modular y organizado, la aplicación utiliza controladores para manejar diferentes rutas y operaciones lógicas asociadas a cada una.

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
### Función:
Esta Cloud Function maneja las solicitudes de retroalimentación del usuario para analizar el sentimiento asociado al feedback proporcionado y almacenarlo.

### Entrada:
- req: Objeto de solicitud HTTP que contiene los parámetros de la solicitud.
- res: Objeto de respuesta HTTP que se utilizará para enviar la respuesta al cliente.
- next: Función de middleware para pasar el control al siguiente middleware.'

### Salida Esperada:
Envía una respuesta HTTP con un mensaje de confirmación (`res.status(statusCodes.OK).send({ message })`) basado en el sentimiento analizado.

### Módulos Utilizados:
- **@google-cloud/language:** Utilizado para acceder a la API de Google Cloud Natural Language y realizar el análisis de sentimiento del feedback del usuario.

### Relación con otras funciones:
- **Relación con detectEmotion:** Utiliza la función `detectEmotion` para analizar el sentimiento del feedback proporcionado.
- **Relación con saveFeedback:** Utiliza la función `saveFeedback` para guardar el feedback junto con su sentimiento en Google Cloud Storage.

### Contribución al Funcionamiento General de la Aplicación:
Esta función es crucial para procesar la retroalimentación del usuario, analizando su sentimiento y almacenándolo para futuros análisis. Ayuda a mejorar la interacción usuario-aplicación al proporcionar respuestas apropiadas según el sentimiento detectado.


