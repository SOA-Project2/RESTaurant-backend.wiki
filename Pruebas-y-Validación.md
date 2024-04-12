## Backend Cloud Function
En el backend se realizan pruebas de integración de todos los servicios. Cada prueba tiene un propósito específico: desde verificar la respuesta adecuada para solicitudes de recomendaciones y sugerencias de hora, hasta asegurarse de que la aplicación maneje correctamente casos de error como retroalimentación vacía o parámetros de consulta inválidos. Al ejecutar estas pruebas de manera regular, se verifica que las rutas de la aplicación funcionen según lo esperado en una variedad de escenarios, garantizando así la calidad y la consistencia del código.

## Recomendación de Comida Cloud Function
- RecommendationError.js:
queryValidatorMiddleware: Este middleware se encarga de validar los parámetros de consulta (query) en las solicitudes HTTP para la recomendación de comida. Verifica que se cumplan las siguientes condiciones:
El número de parámetros de consulta debe ser entre 1 y 2.
Los valores de los parámetros deben ser cadenas de caracteres que contengan solo letras.
Los parámetros deben ser uno de los siguientes valores: "meal", "drink" o "dessert".
Si alguna de estas condiciones no se cumple, se devuelve un error con código de estado 400 (Bad Request).
- CustomRecommendation.js:
getRecommendation: Esta función maneja las solicitudes para obtener recomendaciones personalizadas de comidas. Se evalúan los parámetros de consulta para determinar qué tipo de recomendación se solicita y se verifica la disponibilidad de las opciones solicitadas. Si los parámetros no son válidos o no se encuentra una recomendación, se devuelve un error con código de estado 404 (Not Found). En caso contrario, se devuelve una respuesta con código de estado 200 (OK) y la información de la recomendación.

## Sugerencia de Hora Cloud Function
- ErrorHandler.js:
queryValidatorMiddleware: Este middleware se utiliza para validar los parámetros de consulta (query) en las solicitudes HTTP. Si los parámetros no cumplen con ciertas condiciones (por ejemplo, si faltan, si day es un número o si time contiene letras), se devuelve una respuesta HTTP con un código de estado 400 (Bad Request) y un mensaje de error correspondiente. Si los parámetros son válidos, se pasa el control al siguiente middleware o controlador.
- ScheduleRecommendation.js:
getRecommendation: Esta función maneja las solicitudes para obtener recomendaciones de horarios de reserva. Si el día proporcionado no es válido, se devuelve una respuesta HTTP con un código de estado 400 y un mensaje de error. Si la hora solicitada no está disponible, se busca la siguiente hora disponible en el mismo día o en el siguiente día disponible. Si no hay más días disponibles, se devuelve un código de estado 404 (Not Found) con un mensaje de error. En caso de que el día y la hora sean válidos y estén disponibles, se devuelve una respuesta con un código de estado 200 (OK) y la información de disponibilidad. 
- server.test.js (Unit Tes):
Las pruebas unitarias se enfocan en validar el comportamiento de la ruta GET /schedule/:day?/:time? en la aplicación. Estas pruebas utilizan la biblioteca supertest para enviar solicitudes HTTP a la aplicación y verificar las respuestas recibidas. En el primer caso de prueba, se verifica que al faltar los parámetros day y time, la aplicación responda con un código de estado 400 y un mensaje de error indicando que estos parámetros son obligatorios. En el segundo caso de prueba, se comprueba que si el parámetro day es un número, la aplicación responda con un código de estado 400 y un mensaje de error indicando que el parámetro day no debe ser un número. Por último, en el tercer caso de prueba, se valida que si el parámetro time contiene letras, la aplicación responda con un código de estado 400 y un mensaje de error indicando que el parámetro time no debe contener letras. Estas pruebas garantizan que la aplicación maneje correctamente los errores en los parámetros de entrada y devuelva respuestas adecuadas en cada situación.



## Integración con Google Cloud Natural Language API
En el caso de PostFeedback.js se testeó mediante Jest creando un PostFeedback.spec.js con los siguientes tests para verificar el correcto manejo de errores dentro de él mismo.
- Test de Éxito (200):
Este test verifica si la ruta responde con un código de estado 200 en caso de que la solicitud sea procesada correctamente. Se envía un feedback válido en el cuerpo de la solicitud y se espera que la ruta responda con un código de estado 200.

- Test de Solicitud Incorrecta (400):
Este test evalúa si la ruta responde con un código de estado 400 en caso de que la solicitud contenga un feedback vacío. Se envía un feedback vacío en el cuerpo de la solicitud y se espera que la ruta responda con un código de estado 400.

## Estrategias de Manejo de Errores:
Validación de Parámetros: Se realizan comprobaciones para asegurar que los parámetros proporcionados en las solicitudes sean válidos y cumplan con los requisitos esperados.
Devolver Respuestas con Códigos de Estado Apropiados: Se devuelven respuestas HTTP con códigos de estado adecuados para indicar si la solicitud fue exitosa o si ocurrió algún error.
Registro de Eventos: A través de la función console.log en queryValidatorMiddleware, se registran eventos importantes relacionados con la validación de parámetros para facilitar el seguimiento y la depuración de posibles problemas.