
# Plataforma de Microblogging - Documentación de Alto Nivel

## Resumen

Este proyecto es una plataforma simplificada de microblogging inspirada en Twitter. Permite a los usuarios publicar mensajes cortos (tweets), seguir a otros usuarios y ver una línea de tiempo compuesta por tweets propios y de los usuarios que siguen.

El diseño sigue principios de arquitectura limpia y diseño dirigido por dominio, con foco en escalabilidad y rendimiento, especialmente optimizado para la lectura de timelines.

---

## Arquitectura

El proyecto está estructurado en capas:

- **Capa de Dominio:** Contiene la lógica de negocio central y los modelos del dominio.
- **Capa de Aplicación:** Contiene casos de uso y servicios de aplicación que implementan reglas de negocio.
- **Capa de Infraestructura:** Se encarga de la persistencia, mensajería, integración con servicios externos, etc.
- **Capa de Adaptadores (Entrada/Salida):** Contiene controladores REST y cualquier otra interfaz para comunicación con clientes o sistemas externos.

La arquitectura promueve separación de responsabilidades, facilidad para realizar pruebas y mantenimiento.

---
## Componentes Clave

### 1. Publicación de Tweets

- Los usuarios pueden publicar tweets con un máximo de 280 caracteres.
- El caso de uso `PostTweetUseCase` maneja la lógica para crear y guardar tweets.
- Los tweets se almacenan en una base de datos persistente.

### 2. Seguimiento de Usuarios

- Los usuarios pueden seguir y dejar de seguir a otros usuarios.
- Las relaciones de seguimiento se almacenan y gestionan para componer la línea de tiempo.

### 3. Línea de Tiempo

- La línea de tiempo muestra tweets del usuario y de los usuarios que sigue.
- Está optimizada para un acceso rápido de lectura.
- Se implementa mecanismo de caché usando Redis para mejorar el rendimiento.

---

## Tecnologías

- **Java 21+**
- **Spring Boot** para inyección de dependencias, API REST y configuración de la aplicación.
- **Spring Data JPA** con Hibernate para ORM e interacción con la base de datos.
- **Redis** para caché de datos de la línea de tiempo.
- **JUnit 5 + Mockito** para pruebas unitarias e integradas.
- **Maven** para la construcción y gestión de dependencias.

---

## Cómo Ejecutar la Aplicación

1. **Requisitos Previos:**

   - Tener instalado Java 21 o superior.
   - Tener PostgreSQL o la base de datos relacional que se use configurada.
   - Tener Redis corriendo para la caché (opcional pero recomendado).

2. **Construir:**

   ```bash
   mvn clean install
   ```

3. **Ejecutar:**

   ```bash
   mvn spring-boot:run
   ```

4. **Configuración:**

   - La conexión a la base de datos se configura en `application.properties`.
   - La configuración de Redis también se ajusta en estos archivos.

---

## Pruebas

- Se incluyen pruebas unitarias e integradas.
- Ejecutar las pruebas con Maven:

  ```bash
  mvn test
  ```

- Las pruebas apuntan a cubrir casos de uso, como publicar tweets, seguir usuarios y obtener la línea de tiempo.

---

## Posibles mejoras futuras

- Agregar paginación y filtros para la línea de tiempo.
- Escalar capas de caché y persistencia para grandes volúmenes de usuarios.

---

# Contacto

Para consultas o contribuciones, abrir issues o pull requests en el repositorio principal:  
[https://github.com/dmarra854/microblogging](https://github.com/dmarra854/microblogging)