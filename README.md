# Guía de job workers con Camunda 8.8

Guía paso a paso, en español, para crear job workers con **Camunda 8.8 Self-Managed**, **Spring Boot 3.5** y **Java 25**: desde levantar Camunda en local con Docker Compose hasta ejecutar y probar tus primeros procesos BPMN.

![Operate con una instancia completada del proceso de saludo de la guía y el mensaje que generó el worker](img/proceso-saludo.png)

## Contenido

| Capítulo | Qué aprenderás |
|---|---|
| [01 · Introducción y setup](01-introduccion-y-setup.md) | Qué son un job y un job worker, cómo levantar Camunda con Docker Compose, entrar en Operate y Tasklist, y resolver problemas |
| [02 · Primeros pasos](02-primeros-pasos.md) | Crear el proyecto, conectar con Camunda, programar tres workers (`saludar`, `calcular` y `validar-usuario`), desplegar procesos BPMN y escribir tests |

La configuración por variables de entorno está en [CONFIGURACION.md](CONFIGURACION.md).

## Qué necesitas

- Docker con Docker Compose
- Java 25
- [HTTPie](https://httpie.io/) para las llamadas de los ejemplos (el capítulo 1 explica cómo instalarlo)

Maven no hace falta: el proyecto incluye Maven Wrapper (`./mvnw`).

## Empezar

Levanta Camunda en local:

```bash
mkdir -p ~/camunda-local && cd ~/camunda-local
curl -L https://github.com/camunda/camunda-distributions/releases/download/docker-compose-8.8/docker-compose-8.8.zip -o camunda-8.8.zip
unzip camunda-8.8.zip
docker compose up -d
```

Cuando Operate responda en <http://localhost:8088/operate> (usuario `demo`, contraseña `demo`), clona este repositorio en otra carpeta y arranca la aplicación:

```bash
git clone https://github.com/vicente-priego-aviles/camunda-job-workers-guide.git
cd camunda-job-workers-guide
./mvnw spring-boot:run
```

El código del repositorio es el **punto de partida**: un proyecto Spring Boot con las dependencias y la conexión a Camunda ya configuradas. Los workers, los procesos y los tests los vas creando en el capítulo 2.

| Servicio | Dirección |
|---|---|
| Operate | <http://localhost:8088/operate> |
| Tasklist | <http://localhost:8088/tasklist> |
| API REST de Camunda | <http://localhost:8088/v2> |
| gRPC de Zeebe | `localhost:26500` |
| Tu aplicación | <http://localhost:8090> |

## Más

- [Documentación oficial de Camunda 8](https://docs.camunda.io/)
- [Más proyectos en mi web](https://vicente-priego-aviles.github.io/proyectos/)
- [JavaCadabra](https://java-cadabra.github.io/): cursos y artículos sobre Java

## Licencia

[Apache 2.0](LICENSE)
