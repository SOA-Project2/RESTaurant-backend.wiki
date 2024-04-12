# Estrategias de despliegue para Cloud Functions

## Despliegue manual

- En un enfoque simple, como desarrolladores se puede hacer un deploy manual desde la línea decomando, como la CLI de Google Cloud Platform (gcloud).
- Este método puede ser adecuado para entornos de desarrollo y pruebas donde se realizan pocos despliegues o cambios.

## Despliegue automatizado con integración continua (CI)

- Se configuró un proceso de integración continua que realiza automáticamente el despliegue de Cloud Functions cada vez que se realice un cambio en el repositorio de código. Especificamente cuando se realiza un commit a main, también se puede realizar de manera manual.
- Herramientas de CI/CD como GitHub Actions o GitLab CI/CD pueden ser utilizadas para automatizar el proceso de despliegue. En relación al proyecto se decidió optar por GitHub Actions. 
- Esto permite que cambios en el código se implemente de manera rápida y consistente en el entorno de producción. De esta forma se pueden evitar errores humanos. 

## Control de versiones

- Se utiliza un control de versiones para administrar el código fuente de las Cloud Functions y sus dependencias.
- Es específico, se utiliza una organización donde cada Cloud Function tiene su propio repositorios para sacar provecho a la modularidad de la tecnología de la nube.
- Las herramientas como Git permiten realizar un seguimiento de los cambios en el código, facilitando la colaboración entre desarrolladores y la reversión a versiones anteriores si es necesario.

