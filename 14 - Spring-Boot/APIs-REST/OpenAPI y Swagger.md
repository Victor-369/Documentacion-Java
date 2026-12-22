# Documentar APIs con OpenAPI y Swagger

> Versión de referencia: **Java 25 (LTS)**, **Spring Boot 4.2** y **springdoc-openapi 3.3**. Todos los ejemplos se han compilado y ejecutado, y los documentos OpenAPI que se muestran son los que genera la aplicación de verdad.
>
> Documentos relacionados: [API REST](<../../13 - Web y APIs/Api rest.md>) · [Protocolo HTTP](<../../13 - Web y APIs/Protocolo http.md>) · [DTOs y validación](<DTOs y validacion.md>) · [Gestión de errores](<Gestion de errores.md>) · [Jackson y JSON](<../../13 - Web y APIs/Jackson y json.md>)

## Índice

1. [El problema: ¿cómo se usa esta API?](#1-el-problema-cómo-se-usa-esta-api)
2. [¿Qué es OpenAPI?](#2-qué-es-openapi)
3. [OpenAPI y Swagger: no son lo mismo](#3-openapi-y-swagger-no-son-lo-mismo)
4. [Anatomía de un documento OpenAPI](#4-anatomía-de-un-documento-openapi)
5. [Swagger UI: la documentación que se puede probar](#5-swagger-ui-la-documentación-que-se-puede-probar)
6. [Dos formas de trabajar: primero el código o primero el contrato](#6-dos-formas-de-trabajar-primero-el-código-o-primero-el-contrato)
7. [springdoc-openapi: OpenAPI automático en Spring Boot](#7-springdoc-openapi-openapi-automático-en-spring-boot)
8. [Ejemplo completo paso a paso](#8-ejemplo-completo-paso-a-paso)
9. [Las anotaciones más útiles](#9-las-anotaciones-más-útiles)
10. [La validación aparece sola en la documentación](#10-la-validación-aparece-sola-en-la-documentación)
11. [Configuración con `application.properties`](#11-configuración-con-applicationproperties)
12. [Agrupar la API en varios documentos](#12-agrupar-la-api-en-varios-documentos)
13. [Documentar la seguridad](#13-documentar-la-seguridad)
14. [Documentar los errores](#14-documentar-los-errores)
15. [Buenas prácticas](#15-buenas-prácticas)
16. [Errores frecuentes](#16-errores-frecuentes)
17. [Glosario](#17-glosario)
18. [Referencias](#18-referencias)

---

## 1. El problema: ¿cómo se usa esta API?

Has construido una [API REST](<../../13 - Web y APIs/Api rest.md>) para una tienda. Ahora la van a usar otras personas: el equipo que hace la web, el que hace la aplicación móvil y una empresa de transporte. Todos te preguntan lo mismo:

- ¿Qué direcciones (*endpoints*) hay? ¿Con qué método HTTP se llama a cada una?
- ¿Qué datos hay que enviar? ¿Cuáles son obligatorios? ¿En qué formato?
- ¿Qué devuelve cada una? ¿Qué errores puede dar y qué significan?

Podrías escribir un documento de texto a mano, pero se quedaría **desactualizado** en cuanto cambiaras el código. Lo que se necesita es una descripción de la API que sea **precisa, estándar, que entiendan las personas y los programas, y que se mantenga al día**. Eso es OpenAPI.

> **Analogía:** la carta de un restaurante. Indica qué platos hay, qué lleva cada uno, cuánto cuestan y qué alérgenos tienen. El cliente no necesita entrar en la cocina para saber qué puede pedir. Una documentación OpenAPI es la carta de tu API; y Swagger UI, además, te deja **probar** los platos desde la propia carta.

## 2. ¿Qué es OpenAPI?

La **Especificación OpenAPI** (*OpenAPI Specification*, **OAS**) es un **estándar para describir APIs HTTP** (normalmente REST) en un fichero de texto con formato **JSON** o **YAML**. Ese fichero describe:

- Los *endpoints* disponibles y sus métodos (`GET /productos`, `POST /productos`…).
- Los **parámetros** de cada operación (en la ruta, en la consulta, en las cabeceras).
- El **cuerpo** que se envía y el que se recibe, con todos sus campos y tipos.
- Las posibles **respuestas** y sus códigos de estado (`200`, `201`, `404`…).
- Cómo **autenticarse**.
- Información general: título, versión, contacto, licencia.

Lo importante es que **no depende del lenguaje de programación**: la misma descripción sirve para una API hecha en Java, en Python o en Go, y la pueden leer tanto personas como programas.

### Un poco de historia

| Año | Hito |
|---|---|
| 2010 | Nace **Swagger**, una especificación y un conjunto de herramientas para describir APIs. |
| 2015 | La especificación se dona a la **OpenAPI Initiative**, un consorcio dentro de la Linux Foundation, y pasa a llamarse **OpenAPI**. |
| 2017 | **OpenAPI 3.0**: la versión que popularizó el estándar. |
| 2021 | **OpenAPI 3.1**: se alinea por completo con JSON Schema. Es la que genera por defecto springdoc. |
| 2025 | **OpenAPI 3.2**: añade, entre otras cosas, soporte para respuestas en flujo (*streaming*) y etiquetas jerárquicas. |

## 3. OpenAPI y Swagger: no son lo mismo

Se usan como sinónimos, pero hoy son cosas distintas:

| Nombre | Qué es |
|---|---|
| **OpenAPI** | La **especificación**: las reglas de cómo se escribe la descripción de una API. |
| **Swagger** | Una **familia de herramientas** (de la empresa SmartBear) para trabajar con OpenAPI. |
| **Swagger UI** | La herramienta que convierte un documento OpenAPI en una **página web interactiva**. |
| **Swagger Editor** | Editor web para escribir documentos OpenAPI y ver el resultado al momento. |
| **Swagger Codegen** / **OpenAPI Generator** | Herramientas que **generan código** (clientes y servidores) a partir de un documento OpenAPI. |
| **springdoc-openapi** | Librería **para Spring Boot** que genera el documento OpenAPI leyendo tu código y sirve Swagger UI. |

Regla rápida: **OpenAPI es el «qué»** (el formato); **Swagger son «herramientas»** para trabajar con él.

## 4. Anatomía de un documento OpenAPI

Este es un documento OpenAPI 3.1 en formato YAML, reducido a lo esencial. Describe una API con una sola operación: obtener un producto por su id.

```yaml
openapi: 3.1.0                       # versión de la especificación
info:                                # información general
  title: API de la tienda
  description: Gestión del catálogo de productos
  version: 1.0.0                     # versión de TU API
servers:                             # dónde está publicada
  - url: https://api.tienda.ejemplo.com
tags:                                # grupos de operaciones
  - name: Productos
paths:                               # los endpoints
  /api/v1/productos/{id}:
    get:                             # método HTTP
      tags: [Productos]
      summary: Obtener un producto por su id
      operationId: obtener
      parameters:
        - name: id
          in: path                   # el parámetro va en la ruta
          required: true
          schema:
            type: integer
            format: int64
      responses:
        "200":
          description: Producto encontrado
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductoResponse"   # referencia a un esquema
        "404":
          description: No existe ningún producto con ese id
components:                          # piezas reutilizables
  schemas:
    ProductoResponse:
      type: object
      properties:
        id:
          type: integer
          format: int64
        nombre:
          type: string
        precio:
          type: number
```

| Sección | Para qué sirve |
|---|---|
| `openapi` | Versión de la especificación OpenAPI que se usa. |
| `info` | Título, descripción, versión de la API, contacto y licencia. |
| `servers` | Direcciones donde está disponible la API (desarrollo, pruebas, producción…). |
| `tags` | Etiquetas para agrupar las operaciones en la documentación. |
| `paths` | Cada ruta, con sus métodos, parámetros, cuerpo de la petición y respuestas. |
| `components` | Definiciones reutilizables: **esquemas** de datos (`schemas`), respuestas, parámetros y **esquemas de seguridad** (`securitySchemes`). |
| `$ref` | Referencia a una pieza definida en otro sitio, para no repetirla. |

> El formato de los datos dentro de `schema` sigue el estándar **JSON Schema**: `type` (`string`, `integer`, `number`, `boolean`, `array`, `object`), `format` (`int64`, `date-time`, `email`…), `required`, `minLength`, `maximum`…

## 5. Swagger UI: la documentación que se puede probar

**Swagger UI** lee un documento OpenAPI y genera una página web donde:

- Las operaciones aparecen **agrupadas por etiquetas**, con su método HTTP en color (azul para `GET`, verde para `POST`, naranja para `PUT`, rojo para `DELETE`…).
- Cada operación se despliega y muestra sus parámetros, el cuerpo esperado, **ejemplos** y las posibles respuestas.
- El botón **«Try it out»** permite **rellenar los datos y lanzar la petición de verdad** desde el navegador, viendo la respuesta real, sus cabeceras y el comando `curl` equivalente.
- Al final aparecen los **esquemas** de todos los objetos de datos.

Es como tener [`curl`](<../../13 - Web y APIs/Protocolo http.md>) con una interfaz gráfica y la documentación al lado.

> Existen otras interfaces que leen el mismo documento OpenAPI, como **Redoc** o **Scalar**. springdoc ofrece, además del de Swagger UI, iniciadores (*starters*) para Scalar. El documento OpenAPI es el mismo; solo cambia cómo se muestra.

## 6. Dos formas de trabajar: primero el código o primero el contrato

| | **Primero el código** (*code-first*) | **Primero el contrato** (*contract-first* o *design-first*) |
|---|---|---|
| **Cómo funciona** | Escribes los controladores y una herramienta (springdoc) **genera** el documento OpenAPI leyendo el código. | Escribes primero el documento OpenAPI a mano (o con Swagger Editor) y una herramienta (OpenAPI Generator) **genera** las interfaces de los controladores y los DTO. |
| **Ventajas** | Rápido de empezar; la documentación nunca se desincroniza del código. | El contrato se acuerda antes de programar; los equipos de web y móvil pueden empezar en paralelo con datos simulados. |
| **Inconvenientes** | El contrato «sale» de cómo esté escrito el código; es fácil romperlo sin darse cuenta. | Más preparación inicial y una herramienta de generación en el proceso de compilación. |
| **Cuándo encaja** | APIs internas, equipos pequeños, aprendizaje. | APIs públicas o con muchos consumidores; varios equipos trabajando a la vez. |

Este documento se centra en **primero el código** con springdoc, que es lo más habitual al empezar con Spring Boot.

## 7. springdoc-openapi: OpenAPI automático en Spring Boot

**springdoc-openapi** es una librería que, al arrancar la aplicación, **examina los controladores** (`@RestController`, `@GetMapping`, `@RequestBody`, los *records* de los DTO, las anotaciones de validación…) y **genera el documento OpenAPI** automáticamente. Además, incluye Swagger UI ya configurado.

### Versiones compatibles

Cada versión de springdoc está hecha para una versión concreta de Spring Boot:

| Spring Boot | springdoc-openapi |
|---|---|
| 4.2.x | 3.2.1 – 3.3.x |
| 4.1.x | 3.1.x – 3.2.x |
| 4.0.x | 3.0.x |
| 3.x | 2.x |

> ⚠️ Usar la versión 2.x de springdoc con Spring Boot 4 (o al revés) provoca errores al arrancar. Comprueba siempre la tabla de compatibilidad de la documentación oficial.

### Dependencia

Para una aplicación web con Spring MVC (`spring-boot-starter-webmvc`), basta con **una dependencia**:

```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
    <version>3.3.0</version>
</dependency>
```

En Gradle:

```groovy
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:3.3.0'
```

> A diferencia de los *starters* de Spring Boot, esta dependencia **sí necesita versión**, porque no la gestiona el `parent` de Spring Boot.

| Artefacto | Para qué |
|---|---|
| `springdoc-openapi-starter-webmvc-ui` | Spring MVC + documento OpenAPI + Swagger UI (lo más habitual). |
| `springdoc-openapi-starter-webmvc-api` | Spring MVC + documento OpenAPI, **sin** Swagger UI. |
| `springdoc-openapi-starter-webflux-ui` | Lo mismo para aplicaciones reactivas con WebFlux. |

### Direcciones que aparecen al arrancar

Sin escribir ni una línea de código, al arrancar la aplicación ya están disponibles:

| Dirección | Qué devuelve |
|---|---|
| `http://localhost:8080/v3/api-docs` | El documento OpenAPI en **JSON**. |
| `http://localhost:8080/v3/api-docs.yaml` | El documento OpenAPI en **YAML**. |
| `http://localhost:8080/swagger-ui.html` | Redirige a Swagger UI (`/swagger-ui/index.html`). |

## 8. Ejemplo completo paso a paso

Vamos a documentar una API sencilla de productos.

### Paso 1: información general de la API

Un *bean* de tipo `OpenAPI` rellena la sección `info` del documento:

```java
package com.ejemplo.tienda;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import io.swagger.v3.oas.models.OpenAPI;
import io.swagger.v3.oas.models.info.Contact;
import io.swagger.v3.oas.models.info.Info;
import io.swagger.v3.oas.models.info.License;

@Configuration
class OpenApiConfig {

    @Bean
    OpenAPI tiendaOpenApi() {
        return new OpenAPI()
                .info(new Info()
                        .title("API de la tienda")
                        .description("Gestión del catálogo de productos")
                        .version("1.0.0")
                        .contact(new Contact().name("Equipo de la tienda").email("tienda@ejemplo.com"))
                        .license(new License().name("MIT").url("https://opensource.org/licenses/MIT")));
    }
}
```

### Paso 2: los DTO, descritos con `@Schema`

```java
package com.ejemplo.tienda.producto;

import java.math.BigDecimal;

import io.swagger.v3.oas.annotations.media.Schema;

@Schema(description = "Producto del catálogo")
public record ProductoResponse(
        @Schema(description = "Identificador del producto", example = "1")
        Long id,

        @Schema(description = "Nombre visible del producto", example = "Teclado mecánico")
        String nombre,

        @Schema(description = "Precio en euros, IVA incluido", example = "59.90")
        BigDecimal precio) {
}
```

```java
package com.ejemplo.tienda.producto;

import java.math.BigDecimal;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.DecimalMin;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Size;

@Schema(description = "Datos necesarios para dar de alta un producto")
public record CrearProductoRequest(
        @Schema(description = "Nombre visible del producto", example = "Teclado mecánico")
        @NotBlank @Size(max = 100)
        String nombre,

        @Schema(description = "Precio en euros, IVA incluido", example = "59.90")
        @NotNull @DecimalMin("0.01")
        BigDecimal precio) {
}
```

### Paso 3: el controlador, con sus operaciones documentadas

```java
package com.ejemplo.tienda.producto;

import java.net.URI;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicLong;

import org.springframework.http.MediaType;
import org.springframework.http.ProblemDetail;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.Parameter;
import io.swagger.v3.oas.annotations.media.Content;
import io.swagger.v3.oas.annotations.media.Schema;
import io.swagger.v3.oas.annotations.responses.ApiResponse;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;

@RestController
@RequestMapping(path = "/api/v1/productos", produces = MediaType.APPLICATION_JSON_VALUE)
@Tag(name = "Productos", description = "Consulta y alta de productos del catálogo")
class ProductoController {

    // Almacén en memoria para simplificar el ejemplo
    private final Map<Long, ProductoResponse> productos = new ConcurrentHashMap<>();
    private final AtomicLong secuencia = new AtomicLong();

    @GetMapping
    @Operation(summary = "Listar productos", description = "Devuelve todos los productos del catálogo.")
    List<ProductoResponse> listar() {
        return List.copyOf(productos.values());
    }

    @GetMapping("/{id}")
    @Operation(summary = "Obtener un producto por su id")
    @ApiResponse(responseCode = "200", description = "Producto encontrado")
    @ApiResponse(responseCode = "404", description = "No existe ningún producto con ese id",
            content = @Content(schema = @Schema(implementation = ProblemDetail.class)))
    ResponseEntity<ProductoResponse> obtener(
            @Parameter(description = "Identificador del producto", example = "1") @PathVariable Long id) {
        var producto = productos.get(id);
        return producto == null ? ResponseEntity.notFound().build() : ResponseEntity.ok(producto);
    }

    @PostMapping
    @Operation(summary = "Crear un producto")
    @ApiResponse(responseCode = "201", description = "Producto creado")
    @ApiResponse(responseCode = "400", description = "Los datos enviados no son válidos",
            content = @Content(schema = @Schema(implementation = ProblemDetail.class)))
    ResponseEntity<ProductoResponse> crear(@Valid @RequestBody CrearProductoRequest peticion) {
        long id = secuencia.incrementAndGet();
        var producto = new ProductoResponse(id, peticion.nombre(), peticion.precio());
        productos.put(id, producto);
        return ResponseEntity.created(URI.create("/api/v1/productos/" + id)).body(producto);
    }
}
```

> **`produces = MediaType.APPLICATION_JSON_VALUE`** indica que las respuestas son JSON. Sin él, springdoc no puede saberlo y documenta el tipo de contenido como `*/*` («cualquier cosa»).

### Paso 4: arrancar y mirar

```bash
./mvnw spring-boot:run
```

Abre `http://localhost:8080/swagger-ui.html` en el navegador y verás la etiqueta **Productos** con sus tres operaciones. Para ver el documento generado:

```bash
curl http://localhost:8080/v3/api-docs.yaml
```

Este es un fragmento real de lo que genera springdoc para la operación `GET /api/v1/productos/{id}`:

```yaml
openapi: 3.1.0
info:
  title: API de la tienda
  description: Gestión del catálogo de productos
  contact:
    name: Equipo de la tienda
    email: tienda@ejemplo.com
  license:
    name: MIT
    url: https://opensource.org/licenses/MIT
  version: 1.0.0
servers:
- url: http://localhost:8080
  description: Generated server url
tags:
- name: Productos
  description: Consulta y alta de productos del catálogo
paths:
  /api/v1/productos/{id}:
    get:
      tags:
      - Productos
      summary: Obtener un producto por su id
      operationId: obtener
      parameters:
      - name: id
        in: path
        description: Identificador del producto
        required: true
        schema:
          type: integer
          format: int64
        example: 1
      responses:
        "200":
          description: Producto encontrado
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ProductoResponse"
```

Fíjate en todo lo que springdoc ha deducido **sin que se lo digas**: la ruta, el método, que `id` va en la ruta y es obligatorio, que es un número entero de 64 bits (`Long`), y la estructura de `ProductoResponse` a partir del `record`.

## 9. Las anotaciones más útiles

Las anotaciones pertenecen al paquete `io.swagger.v3.oas.annotations` (librería *swagger-annotations*, que springdoc incluye). **Todas son opcionales**: sin ellas, springdoc ya genera un documento correcto; con ellas, lo **enriqueces** con descripciones y ejemplos.

| Anotación | Dónde se pone | Para qué |
|---|---|---|
| `@Tag(name, description)` | Clase del controlador | Agrupa sus operaciones bajo un título. |
| `@Operation(summary, description)` | Método | Resumen (una línea) y explicación larga de la operación. |
| `@ApiResponse(responseCode, description, content)` | Método (se puede repetir) | Documenta cada posible respuesta y su contenido. |
| `@Parameter(description, example)` | Parámetro del método | Describe un parámetro de ruta, de consulta o de cabecera. |
| `@Schema(description, example)` | `record`, clase o atributo | Describe un modelo de datos o uno de sus campos. |
| `@Hidden` | Clase o método | Oculta un controlador u operación de la documentación. |
| `@SecurityRequirement(name)` | Método o clase | Indica que la operación necesita autenticación (ver apartado 13). |

> 💡 Si compilas con la opción `-parameters` (Spring Boot la activa por defecto con su *parent*), springdoc ya conoce los nombres de los parámetros. Las anotaciones solo hacen falta para añadir descripciones y ejemplos.

## 10. La validación aparece sola en la documentación

springdoc lee las anotaciones de [Bean Validation](<DTOs y validacion.md>) y las traduce a reglas de OpenAPI. Esto es lo que genera para `CrearProductoRequest`:

```json
{
  "type": "object",
  "description": "Datos necesarios para dar de alta un producto",
  "properties": {
    "nombre": {
      "type": "string",
      "description": "Nombre visible del producto",
      "example": "Teclado mecánico",
      "maxLength": 100,
      "minLength": 0
    },
    "precio": {
      "type": "number",
      "description": "Precio en euros, IVA incluido",
      "example": 59.9,
      "minimum": 0.01
    }
  },
  "required": ["nombre", "precio"]
}
```

| Anotación de validación | En OpenAPI |
|---|---|
| `@NotNull`, `@NotBlank`, `@NotEmpty` | El campo aparece en `required`. |
| `@Size(min, max)` | `minLength` / `maxLength` (textos) o `minItems` / `maxItems` (listas). |
| `@Min`, `@Max`, `@DecimalMin`, `@DecimalMax` | `minimum` / `maximum`. |
| `@Pattern(regexp)` | `pattern`. |
| `@Email` | `format: email`. |

Así, **la documentación y la validación nunca se contradicen**: salen de las mismas anotaciones.

## 11. Configuración con `application.properties`

```properties
# Ruta de Swagger UI (por defecto /swagger-ui.html)
springdoc.swagger-ui.path=/documentacion

# Ruta del documento OpenAPI (por defecto /v3/api-docs)
springdoc.api-docs.path=/v3/api-docs

# Ordenar las operaciones por método HTTP y las etiquetas alfabéticamente
springdoc.swagger-ui.operations-sorter=method
springdoc.swagger-ui.tags-sorter=alpha

# Documentar solo una parte de la aplicación
springdoc.packages-to-scan=com.ejemplo.tienda
springdoc.paths-to-match=/api/**
```

### Desactivarlo en producción

Muchas empresas **no publican** la documentación en el entorno de producción. Se puede desactivar con dos propiedades, por ejemplo en un perfil `prod` (ver [perfiles en Spring y Spring Boot](<../Fundamentos/Spring y Spring-Boot.md>)):

```properties
# application-prod.properties
springdoc.api-docs.enabled=false
springdoc.swagger-ui.enabled=false
```

Con ellas, `/v3/api-docs` y Swagger UI devuelven `404`.

## 12. Agrupar la API en varios documentos

Si la API es grande, o tiene una parte pública y otra de administración, se puede dividir en **grupos**. Cada grupo genera su propio documento y Swagger UI muestra un desplegable para elegirlo:

```java
import org.springdoc.core.models.GroupedOpenApi;

@Configuration
class GruposOpenApiConfig {

    @Bean
    GroupedOpenApi apiPublica() {
        return GroupedOpenApi.builder()
                .group("publica")
                .pathsToMatch("/api/v1/productos/**")
                .build();
    }

    @Bean
    GroupedOpenApi apiClientes() {
        return GroupedOpenApi.builder()
                .group("clientes")
                .pathsToMatch("/api/v1/clientes/**")
                .build();
    }
}
```

Cada grupo tiene su dirección: `/v3/api-docs/publica`, `/v3/api-docs/clientes`.

## 13. Documentar la seguridad

Si la API exige un **token** (por ejemplo, un JWT en la cabecera `Authorization: Bearer ...`), se declara un **esquema de seguridad** y se indica qué operaciones lo necesitan:

```java
import io.swagger.v3.oas.annotations.enums.SecuritySchemeType;
import io.swagger.v3.oas.annotations.security.SecurityScheme;

@Configuration
@SecurityScheme(name = "token", type = SecuritySchemeType.HTTP, scheme = "bearer", bearerFormat = "JWT")
class SeguridadOpenApiConfig {
}
```

```java
import io.swagger.v3.oas.annotations.security.SecurityRequirement;

@PostMapping
@Operation(summary = "Crear un producto", security = @SecurityRequirement(name = "token"))
ResponseEntity<ProductoResponse> crear(@Valid @RequestBody CrearProductoRequest peticion) { ... }
```

En Swagger UI aparecerá un botón **«Authorize»** donde pegar el token, y un candado junto a las operaciones protegidas. El documento OpenAPI incluirá:

```yaml
components:
  securitySchemes:
    token:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

> Documentar la seguridad **no protege** la API: solo la describe. La protección real se configura con Spring Security.

## 14. Documentar los errores

Una buena documentación no solo describe el caso feliz: también **qué errores puede devolver** cada operación. Si la API usa el formato estándar *Problem Details* (RFC 9457) con `ProblemDetail` (ver [Gestión de errores](<Gestion de errores.md>)), basta con indicarlo en cada `@ApiResponse`:

```java
@ApiResponse(responseCode = "404", description = "No existe ningún producto con ese id",
        content = @Content(schema = @Schema(implementation = ProblemDetail.class)))
```

springdoc añadirá el esquema `ProblemDetail` (con `type`, `title`, `status`, `detail` e `instance`) a la sección `components`, y quien use la API sabrá qué forma tienen los errores.

## 15. Buenas prácticas

- **Describe para quien no ha visto el código**: resúmenes cortos en `@Operation`, descripciones claras en `@Schema` y **ejemplos realistas**.
- **Documenta los errores**, no solo las respuestas correctas.
- **Usa DTO (`record`) en la API**, nunca las entidades de JPA: el documento OpenAPI mostraría todos sus campos internos (ver [DTOs y validación](<DTOs y validacion.md>)).
- **Indica el tipo de contenido** (`produces = MediaType.APPLICATION_JSON_VALUE`) para evitar el `*/*`.
- **Versiona la API** (`/api/v1/...`) y refleja la versión en `info.version`.
- **Guarda el documento OpenAPI** en el repositorio o publícalo en cada versión: así los cambios del contrato se pueden revisar.
- **Desactiva Swagger UI en producción** si la API no es pública.
- **Usa Swagger UI para probar, no para sustituir a las pruebas automáticas**.

## 16. Errores frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| La aplicación no arranca tras añadir springdoc. | Versión de springdoc incompatible con la de Spring Boot. | Consulta la tabla del apartado 7. |
| Swagger UI da `404`. | Ruta cambiada con `springdoc.swagger-ui.path`, o desactivado por propiedad. | Revisa las propiedades `springdoc.*` del perfil activo. |
| Las respuestas aparecen como `*/*`. | El controlador no declara `produces`. | Añade `produces = MediaType.APPLICATION_JSON_VALUE`. |
| Aparecen campos internos (contraseñas, ids de base de datos). | Se devuelven entidades en lugar de DTO. | Devuelve `record` diseñados para la API. |
| Un controlador no aparece. | Está fuera de `packages-to-scan` o `paths-to-match`, o tiene `@Hidden`. | Revisa la configuración. |
| «Try it out» falla con errores de CORS. | La UI y la API se sirven desde orígenes distintos. | Configura CORS en Spring o sirve ambas desde el mismo origen. |

## 17. Glosario

| Término | Significado |
|---|---|
| **OpenAPI (OAS)** | Estándar para describir APIs HTTP en un fichero JSON o YAML. |
| **Documento OpenAPI** | Fichero que describe una API concreta siguiendo el estándar OpenAPI. |
| **Swagger** | Familia de herramientas para trabajar con OpenAPI. |
| **Swagger UI** | Página web interactiva generada a partir de un documento OpenAPI. |
| **springdoc-openapi** | Librería que genera el documento OpenAPI de una aplicación Spring Boot y sirve Swagger UI. |
| **Esquema** (*schema*) | Descripción de la forma de un dato: tipo, campos, obligatoriedad, límites. |
| **JSON Schema** | Estándar para describir la estructura de datos JSON, usado dentro de OpenAPI. |
| **YAML** | Formato de texto para datos estructurados, basado en la sangría; alternativa a JSON. |
| ***Code-first*** | Escribir el código primero y generar el contrato a partir de él. |
| ***Contract-first*** | Escribir el contrato primero y generar código a partir de él. |
| **Contrato de la API** | Descripción formal de lo que ofrece una API y cómo usarla. |
| **Etiqueta** (*tag*) | Nombre con el que se agrupan operaciones relacionadas. |

## 18. Referencias

- OpenAPI Specification (Swagger): <https://swagger.io/specification/>
- OpenAPI Initiative: <https://www.openapis.org/>
- Especificación OpenAPI 3.2.0: <https://spec.openapis.org/oas/v3.2.0.html>
- Swagger UI: <https://swagger.io/tools/swagger-ui/>
- Swagger UI (proyecto de código abierto): <https://swagger.io/open-source/swagger-ui/>
- Swagger Editor: <https://editor.swagger.io/>
- springdoc-openapi: <https://springdoc.org/>
- OpenAPI Generator (generación de código, *contract-first*): <https://openapi-generator.tech/>
- RFC 9457 — Problem Details for HTTP APIs: <https://www.rfc-editor.org/rfc/rfc9457>
