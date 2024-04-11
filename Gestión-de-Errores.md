# Ejemplos de Manejo de Errores en la Aplicación

## 1. Error 404 - Recurso No Encontrado

### Controlador: `Recommendations`

- **Escenario 1:** 
  - **Solicitud:** El usuario solicita una recomendación de comida para un plato que no está disponible en el sistema.
  - **Resultado:** La aplicación devuelve un error 404 con el mensaje "No se pudo encontrar una recomendación para ese plato".

- **Escenario 2:** 
  - **Solicitud:** El usuario solicita una sugerencia de hora para una reserva pero no hay ningún día disponible.
  - **Resultado:** La aplicación devuelve un error 404 con el mensaje "No hay ningún día disponible".

## 2. Error 400 - Solicitud Incorrecta

### Controladores: `Recommendations`, `HourSuggestions`

- **Escenario 1 (getRecommendation):**
  - **Solicitud:** El usuario solicita una recomendación de comida pero no proporciona ningún parámetro.
  - **Resultado:** La aplicación devuelve un error 400 con el mensaje "Respuesta incorrecta. El número de parámetros de la consulta es inválido. Debe ser entre 1 y 2. O valores de consulta no válidos, deben ser uno de [comida, bebida, postre]. Los valores no deben contener números o letras inválidas".

- **Escenario 2 (getHourSuggestions):**
  - **Solicitud:** El usuario solicita una sugerencia de hora para una reserva pero no proporciona el día de la semana.
  - **Resultado:** La aplicación devuelve un error 400 con el mensaje "Respuesta incorrecta. El día de la semana es obligatorio para sugerir una hora".

- **Escenario 3 (getHourSuggestions):**
  - **Solicitud:** El usuario proporciona un número incorrecto de parámetros o valores inválidos en la consulta.
  - **Resultado:** La aplicación devuelve un error 400 con el mensaje "Respuesta de Solicitud Incorrecta. Nombre de día de la semana inválido. [Lunes, Martes, Miércoles, Jueves, Viernes, Sábado o Domingo]. O hora del día inválida, formato de 24 horas y no debe contener letras alfabéticas. Día y hora son parámetros obligatorios."


## 3. Error 500 - Error Interno del Servidor

### Controladores: `Recommendations`, `HourSuggestions`, `SendFeedback`

- **Escenario 1 (Cualquier controlador):**
  - **Solicitud:** Se produce un error interno en el servidor al procesar la solicitud.
  - **Resultado:** La aplicación devuelve un error 500 con el mensaje "Error interno del servidor".

