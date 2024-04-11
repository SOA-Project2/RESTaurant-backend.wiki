## Frontend Cloud Function

## Backend Cloud Function

## Recomendación de Comida Cloud Function

## Sugerencia de Hora Cloud Function
- ErrorHandler.js:
queryValidatorMiddleware: Este middleware se utiliza para validar los parámetros de consulta (query) en las solicitudes HTTP. Si los parámetros no cumplen con ciertas condiciones (por ejemplo, si faltan, si day es un número o si time contiene letras), se devuelve una respuesta HTTP con un código de estado 400 (Bad Request) y un mensaje de error correspondiente. Si los parámetros son válidos, se pasa el control al siguiente middleware o controlador.
- Schedulerecommendation.js:
getRecommendation: Esta función maneja las solicitudes para obtener recomendaciones de horarios de reserva. Si el día proporcionado no es válido, se devuelve una respuesta HTTP con un código de estado 400 y un mensaje de error. Si la hora solicitada no está disponible, se busca la siguiente hora disponible en el mismo día o en el siguiente día disponible. Si no hay más días disponibles, se devuelve un código de estado 404 (Not Found) con un mensaje de error. En caso de que el día y la hora sean válidos y estén disponibles, se devuelve una respuesta con un código de estado 200 (OK) y la información de disponibilidad.

## Integración con Google Cloud Natural Language API

## Estrategias de Manejo de Errores:
Validación de Parámetros: Se realizan comprobaciones para asegurar que los parámetros proporcionados en las solicitudes sean válidos y cumplan con los requisitos esperados.
Devolver Respuestas con Códigos de Estado Apropiados: Se devuelven respuestas HTTP con códigos de estado adecuados para indicar si la solicitud fue exitosa o si ocurrió algún error.
Registro de Eventos: A través de la función console.log en queryValidatorMiddleware, se registran eventos importantes relacionados con la validación de parámetros para facilitar el seguimiento y la depuración de posibles problemas.