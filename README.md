# Bunker Breakout

Juego de decisiones implementado como aplicación web Java. Un servlet recibe las respuestas y la lógica de la partida determina la siguiente pantalla. El progreso queda en la sesión HTTP y las vistas JSP muestran las preguntas y el resultado.

El proyecto incluye pruebas con JUnit y Mockito para la lógica de juego, la sesión y el servlet.

## Ejecución local

El [POM](pom.xml) configura Java 11 como objetivo de compilación y genera un WAR.

```bash
mvn test
mvn package
```

Despliega el WAR de `target/` en un contenedor compatible con la versión de Jakarta Servlet declarada en el POM. Abre la raíz del contexto. La partida se atiende en la ruta local `/game`.
