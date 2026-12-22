# Arquitectura avanzada en Spring Boot

## ¿Qué es la arquitectura de software?

La **arquitectura** de una aplicación es su estructura de alto nivel: cómo se divide en partes, qué responsabilidad tiene cada una y cómo se comunican. Son las decisiones que más cuesta cambiar después.

Una buena arquitectura consigue que la aplicación sea:

- **fácil de entender**: se sabe dónde está cada cosa;
- **fácil de cambiar**: un cambio afecta a pocas partes;
- **fácil de probar**: cada parte se puede probar por separado;
- **independiente de los detalles**: la base de datos o el *framework* se pueden sustituir con un coste razonable.

## Patrones de arquitectura de software

En *Software Architecture Patterns* (O'Reilly), Mark Richards describe cinco patrones muy extendidos:

| Patrón | Idea principal | Cuándo encaja |
|---|---|---|
| **Por capas** (*layered*) | El código se divide en capas horizontales (presentación, negocio, persistencia…), cada una con una responsabilidad. | Punto de partida habitual; aplicaciones de gestión. |
| **Dirigida por eventos** (*event-driven*) | Componentes desacoplados que se comunican publicando y reaccionando a eventos. | Sistemas asíncronos, con mucho volumen o muchos consumidores de la misma información. |
| **Microkernel** (*plug-in*) | Un núcleo mínimo al que se añaden funcionalidades como módulos enchufables. | Productos que se personalizan por cliente; herramientas extensibles (como un IDE). |
| **Microservicios** | La aplicación es un conjunto de servicios pequeños que se despliegan por separado. | Sistemas grandes con varios equipos y necesidades de escalado distintas. |
| **Basada en espacio** (*space-based*) | Los datos se mantienen en memoria replicada entre varias unidades de procesamiento para evitar el cuello de botella de la base de datos. | Picos de carga muy altos e impredecibles. |

No son excluyentes: un microservicio puede estar organizado por capas internamente y comunicarse con otros mediante eventos.

## Arquitectura por capas, en profundidad

```
 ┌──────────────────────────┐
 │      Presentación        │  @RestController, DTOs
 ├──────────────────────────┤
 │        Negocio           │  @Service, reglas
 ├──────────────────────────┤
 │      Persistencia        │  Repositorios
 ├──────────────────────────┤
 │      Base de datos       │
 └──────────────────────────┘
```

### Capas cerradas y abiertas

- Una capa **cerrada** obliga a pasar por ella: la presentación no puede llamar directamente a la persistencia, tiene que pasar por el negocio. Así se consigue el **aislamiento entre capas**: cambiar una capa no afecta a las que no la usan directamente.
- Una capa **abierta** se puede saltar. Se usa a veces para capas de servicios compartidos (utilidades, registro de *logs*…).

Por defecto, conviene que todas las capas sean **cerradas**.

### El antipatrón "sumidero" (*architecture sinkhole*)

Ocurre cuando muchas peticiones atraviesan las capas **sin que ninguna haga nada**: el controlador llama al servicio, que solo llama al repositorio, que solo hace una consulta. Richards propone como referencia la regla 80-20: si alrededor del 20 % de las peticiones son así, es normal; si son la gran mayoría, la arquitectura por capas quizá no es la adecuada o las capas están mal definidas.

### El límite de la arquitectura por capas clásica

En la versión clásica, **la capa de negocio depende de la de persistencia**: el servicio usa directamente un `JpaRepository` y las entidades JPA. Eso significa que las reglas de negocio quedan atadas a JPA y a la base de datos. El siguiente apartado presenta las arquitecturas que lo resuelven.

## Arquitectura limpia y hexagonal

Las arquitecturas **limpia** (*Clean Architecture*, Robert C. Martin) y **hexagonal** (*Ports and Adapters*, Alistair Cockburn) dan respuesta a ese límite. Comparten una idea:

> **El núcleo de la aplicación (el dominio y los casos de uso) no depende de nada externo. Son los detalles (web, base de datos, *frameworks*) los que dependen del núcleo.**

El núcleo define **interfaces** (puertos) con lo que necesita, y la infraestructura las **implementa** (adaptadores). Así, las dependencias apuntan siempre hacia dentro: es el principio de inversión de dependencias aplicado a toda la aplicación.

Cada una tiene su propio documento, con ejemplos completos en Java y en Spring Boot:

| Documento | Qué encontrarás |
|---|---|
| [Arquitectura hexagonal](<Arquitectura hexagonal.md>) | El problema que plantea Cockburn, dentro y fuera, puertos y adaptadores, lado conductor y conducido, desarrollo por etapas, un ejemplo completo con Spring Boot, cómo probar cada pieza y cómo vigilar las reglas con ArchUnit. |
| [Arquitectura limpia](<Arquitectura limpia.md>) | Interactores y estructuras de datos simples, los círculos (entidades, casos de uso, adaptadores de interfaz y *frameworks*), la regla de dependencia, cómo cruzar las fronteras, *Screaming Architecture* y su equivalencia con la hexagonal. |

> **No hay una arquitectura "mejor" en abstracto.** Para un CRUD sencillo, la arquitectura por capas basta. Cuando las reglas de negocio son ricas y la aplicación va a vivir muchos años, la arquitectura limpia o hexagonal compensa su coste.

## *Package by feature*

### *Package by layer* frente a *package by feature*

```
Por capa                           Por funcionalidad
──────────────                     ─────────────────
controller/                        cliente/
  ClienteController                  ClienteController
  PedidoController                   ClienteService
service/                             ClienteRepository
  ClienteService                     Cliente
  PedidoService                    pedido/
repository/                          PedidoController
  ClienteRepository                  PedidoService
  PedidoRepository                   PedidoRepository
model/                               Pedido
  Cliente
  Pedido
```

En **package by layer**, el primer nivel de carpetas dice **qué tipo de clase** es. En **package by feature**, dice **de qué parte del negocio** trata.

### Ventajas de organizar por funcionalidad

- **Alta cohesión:** todo lo que cambia junto está junto. Para modificar "pedidos" no hay que saltar entre cinco carpetas.
- **Encapsulación real:** las clases que no necesitan verse desde fuera pueden ser **package-private** (sin `public`). Con *package by layer* todo tiene que ser `public`, porque el controlador y el servicio están en paquetes distintos.
- **Visión del negocio:** al abrir el proyecto, la estructura cuenta qué hace la aplicación.
- **Camino hacia la modularidad:** un paquete bien aislado se puede convertir más adelante en un módulo o un microservicio.

### Combinación con capas o con arquitectura hexagonal

Ambas ideas se combinan: primer nivel por funcionalidad y, **dentro** de cada una, capas o puertos y adaptadores (como en el ejemplo de la [arquitectura hexagonal](<Arquitectura hexagonal.md>)).

### Reglas para que funcione

- Cada funcionalidad expone **pocas clases públicas** (su API); el resto es interno.
- Una funcionalidad no accede a las clases internas de otra: lo hace a través de su API pública.
- Lo compartido de verdad (configuración global, gestión de errores común) va en un paquete aparte, por ejemplo `comun`.
- Evita las dependencias circulares entre funcionalidades.

> **Spring Modulith** es un proyecto de Spring que ayuda a estructurar aplicaciones por módulos de negocio y permite **verificar en una prueba** que los módulos no se saltan sus límites.

## Principios de diseño que sustentan todo lo anterior

| Principio | En la práctica |
|---|---|
| **Responsabilidad única** (SRP) | Cada clase tiene un único motivo para cambiar. |
| **Abierto/cerrado** (OCP) | Añadir comportamiento nuevo sin modificar el existente (por ejemplo, una nueva implementación de un puerto). |
| **Sustitución de Liskov** (LSP) | Cualquier implementación de una interfaz debe poder usarse en lugar de otra. |
| **Segregación de interfaces** (ISP) | Interfaces pequeñas y específicas mejor que una enorme. |
| **Inversión de dependencias** (DIP) | Los módulos de alto nivel dependen de abstracciones, no de detalles. Es la base de los puertos y adaptadores. |

Juntos se conocen como **SOLID**.

## Resumen

- Los patrones clásicos son: **por capas, dirigida por eventos, microkernel, microservicios y basada en espacio**.
- La arquitectura **por capas** es el punto de partida; mantén las capas **cerradas** y vigila el antipatrón **sumidero**.
- La arquitectura **limpia/hexagonal** pone el dominio en el centro: los detalles técnicos dependen del núcleo a través de **puertos** (interfaces) y **adaptadores** (implementaciones). Se explican a fondo en [Arquitectura hexagonal](<Arquitectura hexagonal.md>) y [Arquitectura limpia](<Arquitectura limpia.md>).
- **Package by feature** agrupa el código por área de negocio y permite ocultar clases internas.
- Elige la arquitectura según la **complejidad real** del problema.

## Referencias

- Mark Richards — Software Architecture Patterns (O'Reilly): <https://www.oreilly.com/library/view/software-architecture-patterns/9781491971437/>
- Philipp Hauer — Package by Feature: <https://phauer.com/2020/package-by-feature/>
- Spring Modulith: <https://spring.io/projects/spring-modulith>
