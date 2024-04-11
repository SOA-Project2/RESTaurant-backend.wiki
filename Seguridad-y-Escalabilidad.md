## Seguridad:

- Validación de Entradas: Se realizó una validación exhaustiva de todas las entradas de usuario para prevenir ataques de inyección de código y otras vulnerabilidades. Se utilizan bibliotecas como Joi para validar y sanitizar los datos.

- Gestión de Errores: Se manejan los errores de manera segura para evitar la divulgación de información sensible. Se utilizan códigos de estado HTTP apropiados y mensajes de error genéricos.

## Escalabilidad:

- Diseño para la Escalabilidad Horizontal: La arquitectura se diseñó teniendo en cuenta la escalabilidad horizontal, lo que permite agregar más instancias de servicios para manejar un mayor volumen de solicitudes. Se utilizan servicios de Google Cloud Platform como App Engine para escalar automáticamente según la demanda.

- Utilización de Servicios de Google Cloud Platform: Se aprovechan los servicios de Google Cloud Platform diseñados para escalar, como Cloud Functions y Pub/Sub, para gestionar la carga de manera eficiente y asegurar la escalabilidad de la aplicación.