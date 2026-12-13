# Bunker Breakout

Juego narrativo de decisiones implementado como aplicación web Java. Cada respuesta cambia el rumbo de la partida. El servidor conserva el progreso del jugador entre solicitudes mediante una sesión HTTP.

## Qué muestra

- Un servlet recibe las acciones y delega la validación y el avance de la partida.
- Las vistas JSP presentan las preguntas, el resultado y el cierre de la partida.
- Las pruebas con JUnit y Mockito cubren la lógica de juego, la gestión de sesión y el servlet.

## Compilar y ejecutar

El [`pom.xml`](pom.xml) configura **Java 11** como objetivo de compilación y genera un archivo WAR.

```bash
mvn test
mvn package
```

Despliega el WAR generado en `target/` en un contenedor compatible con la versión de Jakarta Servlet declarada en el POM. Abre la raíz del contexto de la aplicación. El flujo de la partida se atiende en `/game` dentro de ese contexto.
