# BookPoint

**Sistema de e-commerce de librería basado en microservicios.**
Repositorio *paraguas* que reúne, mediante **submódulos de Git**, el API Gateway y todos los microservicios que componen el ecosistema BookPoint.

Cada microservicio vive en su propio repositorio y se desarrolla de forma independiente; este repositorio los integra en un único punto para clonar, documentar y levantar el sistema completo.

---

## 📑 Tabla de contenidos

1. [Arquitectura](#-arquitectura)
2. [Microservicios](#-microservicios)
3. [Diagrama de comunicación](#-diagrama-de-comunicación)
4. [Stack tecnológico](#-stack-tecnológico)
5. [Estructura del repositorio](#-estructura-del-repositorio)
6. [Clonar el proyecto (con submódulos)](#-clonar-el-proyecto-con-submódulos)
7. [Cómo se montó este repositorio](#-cómo-se-montó-este-repositorio)
8. [Levantar el sistema](#-levantar-el-sistema)
9. [Configuración del API Gateway](#-configuración-del-api-gateway)
10. [Trabajar con submódulos en el día a día](#-trabajar-con-submódulos-en-el-día-a-día)
11. [Convenciones del proyecto](#-convenciones-del-proyecto)
12. [Equipo](#-equipo)
13. [Pendientes y notas](#-pendientes-y-notas)

---

## 🏗️ Arquitectura

BookPoint sigue una arquitectura de **microservicios** detrás de un **API Gateway** (Spring Cloud Gateway). El cliente nunca habla directo con un microservicio: todas las peticiones entran por el gateway en el puerto `8080`, que las enruta al servicio correspondiente según el path.

Los microservicios se comunican entre sí mediante **REST** (usando `RestTemplate`) y cada uno administra su **propia base de datos MySQL** (patrón *database-per-service*). Varios servicios exponen sus respuestas con **HATEOAS**.

```
                          ┌─────────────────────────┐
        Cliente  ───────► │   API Gateway  (8080)   │
        (Postman,         │   Spring Cloud Gateway  │
         Front, etc.)     └────────────┬────────────┘
                                       │  enruta por path
        ┌──────────────┬──────────────┼──────────────┬──────────────┐
        ▼              ▼              ▼              ▼              ▼
   ms-usuario     ms-catalogo    ms-pedidos     ms-bodega      ms-soporte
   ms-cupones     ms-inventario  ms-carro       ms-sucursal    ms-traslado
   ms-autentificacion            ms-envio
```

---

## 🧩 Microservicios

Todos los servicios están construidos con **Java + Spring Boot 4** y exponen una API REST bajo el prefijo `/api/v1`. La siguiente tabla resume cada uno:

| Servicio            | Submódulo            | Repositorio                     | Puerto | Ruta base (vía Gateway)                                   |
| ------------------- | -------------------- | ------------------------------- | ------ | --------------------------------------------------------- |
| **API Gateway**     | `api-gateway`        | `IartSz/BookPoint-API`          | `8080` | — (punto de entrada)                                      |
| **Pedidos**         | `ms-pedidos`         | `IartSz/BookPoint-pedidos`      | `8081` | `/api/v1/pedidos`                                         |
| **Carro**           | `ms-carro`           | `IartSz/carro`                  | `8082` | `/api/v1/carrito`                                         |
| **Usuario**         | `ms-usuario`         | `IartSz/usuario`                | `8083` | `/api/v1/usuarios`                                        |
| **Soporte**         | `ms-soporte`         | `Maxwell-RT/Soporte`            | `8084` | `/api/v1/soporte`                                         |
| **Cupones**         | `ms-cupones`         | `IartSz/cupones`                | `8085` | `/api/v1/cupones`                                         |
| **Traslado**        | `ms-traslado`        | `Maxwell-RT/Trasladar`          | `8088` | `/api/v1/traslados` *(por confirmar)*                     |
| **Catálogo**        | `ms-catalogo`        | `dapicarte/catalogo`            | `8090` | `/api/v1/productos`, `/categoria`, `/resenias`, `/catalogo` |
| **Inventario**      | `ms-inventario`      | `dapicarte/inventario`          | `8091` | `/api/v1/inventario`                                      |
| **Sucursal**        | `ms-sucursal`        | `dapicarte/sucursal`            | `8092` | `/api/v1/sucursales`                                      |
| **Bodega**          | `ms-bodega`          | `dapicarte/bodega`              | `8093` | `/api/v1/bodega`                                          |
| **Autentificación** | `ms-autentificacion` | `dapicarte/autentificacion`     | `8094` | `/api/v1/autentificacion`                                 |
| **Envío**           | `ms-envio`           | `dapicarte/envio`               | `8095` | `/api/v1/envios`                                          |

### Responsabilidad de cada microservicio

- **API Gateway** — Punto único de entrada. Enruta cada petición al microservicio correspondiente según el path.
- **Usuario** — Gestión de usuarios (registro, consulta por id y por correo). Servicio *proveedor*.
- **Autentificación** — Login y registro del historial de accesos. Verifica credenciales contra `ms-usuario`.
- **Catálogo** — Administra productos (libros y útiles), categorías y reseñas. Servicio *proveedor*.
- **Inventario** — Controla el stock por bodega, alertas de stock mínimo y descuento de stock al procesar pedidos.
- **Carro** — Construye el carrito de compra (productos, cantidades, tipo de entrega y cupón).
- **Cupones** — Catálogo de cupones de descuento. Servicio *proveedor*.
- **Pedidos** — Orquesta la creación de pedidos consultando usuario, carro y cupones.
- **Envío** — Gestiona el despacho de los pedidos y el estado del envío (`PREPARANDO`, `EN_CAMINO`, `ENTREGADO`).
- **Bodega** — Gestión de bodegas; se enriquece con datos de sucursal e inventario.
- **Sucursal** — Gestión de sucursales; consulta bodega e inventario.
- **Soporte** — Tickets de soporte (crear, listar, actualizar, cerrar, eliminar).
- **Traslado** — Traslados de stock/productos entre ubicaciones.

---

## 🔗 Diagrama de comunicación

Relaciones de consumo entre microservicios (la flecha apunta al servicio consultado vía `RestTemplate`):

```mermaid
flowchart TD
    Cliente([Cliente]) --> GW[API Gateway :8080]

    GW --> USU[ms-usuario :8083]
    GW --> AUT[ms-autentificacion :8094]
    GW --> CAT[ms-catalogo :8090]
    GW --> INV[ms-inventario :8091]
    GW --> CAR[ms-carro :8082]
    GW --> CUP[ms-cupones :8085]
    GW --> PED[ms-pedidos :8081]
    GW --> ENV[ms-envio :8095]
    GW --> BOD[ms-bodega :8093]
    GW --> SUC[ms-sucursal :8092]
    GW --> SOP[ms-soporte :8084]
    GW --> TRA[ms-traslado :8088]

    AUT --> USU
    CAR --> USU
    CAR --> CAT
    CAR --> CUP
    PED --> USU
    PED --> CAR
    PED --> CUP
    ENV --> PED
    INV --> CAT
    BOD --> SUC
    BOD --> INV
    SUC --> BOD
    SUC --> INV
```

> **Servicios proveedores** (no consumen a otros): `ms-usuario`, `ms-catalogo`, `ms-cupones`.
> **Nota:** existe una relación cruzada entre `ms-bodega` y `ms-sucursal` (cada uno consulta al otro).

---

## 🛠️ Stack tecnológico

| Categoría            | Tecnología                                                        |
| -------------------- | ----------------------------------------------------------------- |
| Lenguaje             | Java 17+ (servicios de IartSz) / Java 24 (servicios de dapicarte) |
| Framework            | Spring Boot 4 (4.0.6)                                             |
| Gateway              | Spring Cloud Gateway                                              |
| Web                  | Spring Web MVC                                                    |
| Hipermedia           | Spring HATEOAS (`EntityModel` / `CollectionModel`)               |
| Persistencia         | Spring Data JPA                                                   |
| Base de datos (prod) | MySQL — una por servicio (*database-per-service*)                |
| Base de datos (test) | H2 en memoria                                                     |
| Comunicación inter-MS| RestTemplate                                                      |
| Documentación API    | SpringDoc OpenAPI / Swagger                                       |
| Utilidades           | Lombok, Jackson, Spring Boot Actuator                            |
| Testing              | JUnit 5, Mockito, MockMvc                                         |
| Cobertura            | JaCoCo                                                            |
| Build                | Maven (Maven Wrapper incluido en cada servicio)                  |

---

## 📂 Estructura del repositorio

```
BookPoint/
├── README.md                 ← este archivo
├── .gitmodules               ← definición de los submódulos
├── api-gateway/              ← submódulo → IartSz/BookPoint-API
├── ms-usuario/               ← submódulo → IartSz/usuario
├── ms-autentificacion/       ← submódulo → dapicarte/autentificacion
├── ms-catalogo/              ← submódulo → dapicarte/catalogo
├── ms-inventario/            ← submódulo → dapicarte/inventario
├── ms-carro/                 ← submódulo → IartSz/carro
├── ms-cupones/               ← submódulo → IartSz/cupones
├── ms-pedidos/               ← submódulo → IartSz/BookPoint-pedidos
├── ms-envio/                 ← submódulo → dapicarte/envio
├── ms-bodega/                ← submódulo → dapicarte/bodega
├── ms-sucursal/              ← submódulo → dapicarte/sucursal
├── ms-soporte/               ← submódulo → Maxwell-RT/Soporte
└── ms-traslado/              ← submódulo → Maxwell-RT/Trasladar
```

> Un submódulo guarda un **puntero a un commit específico** de cada repositorio, no una copia de su código. Por eso el repo paraguas es muy liviano.

---

## 📥 Clonar el proyecto (con submódulos)

**Opción A — clonar todo de una vez** (recomendado):

```bash
git clone --recurse-submodules https://github.com/IartSz/BookPoint.git
cd BookPoint
```

**Opción B — ya clonaste sin submódulos:**

```bash
git clone https://github.com/IartSz/BookPoint.git
cd BookPoint
git submodule update --init --recursive
```

---

## ⚙️ Cómo se montó este repositorio

> Esta sección documenta los comandos que se usaron para crear el paraguas. **No necesitas ejecutarlos** si solo vas a clonar el proyecto.

Partiendo del repositorio `BookPoint` ya creado en GitHub:

```bash
git clone https://github.com/IartSz/BookPoint.git
cd BookPoint

# Gateway
git submodule add https://github.com/IartSz/BookPoint-API.git        api-gateway

# Microservicios de IartSz
git submodule add https://github.com/IartSz/usuario.git              ms-usuario
git submodule add https://github.com/IartSz/carro.git                ms-carro
git submodule add https://github.com/IartSz/cupones.git              ms-cupones
git submodule add https://github.com/IartSz/BookPoint-pedidos.git    ms-pedidos

# Microservicios de dapicarte
git submodule add https://github.com/dapicarte/autentificacion.git   ms-autentificacion
git submodule add https://github.com/dapicarte/catalogo.git          ms-catalogo
git submodule add https://github.com/dapicarte/inventario.git        ms-inventario
git submodule add https://github.com/dapicarte/sucursal.git          ms-sucursal
git submodule add https://github.com/dapicarte/bodega.git            ms-bodega
git submodule add https://github.com/dapicarte/envio.git             ms-envio

# Microservicios de Maxwell-RT
git submodule add https://github.com/Maxwell-RT/Soporte.git          ms-soporte
git submodule add https://github.com/Maxwell-RT/Trasladar.git        ms-traslado

# Confirmar y publicar
git add .
git commit -m "Integrar gateway y microservicios como submódulos + documentación"
git push origin main
```

---

## 🚀 Levantar el sistema

Cada servicio necesita su base de datos MySQL creada previamente (los nombres por defecto son `bookpoint_<servicio>` o `<servicio>db`, revisa el `application.properties` de cada uno).

Como hay dependencias entre servicios, conviene arrancarlos en este **orden** (primero los proveedores):

1. **Base** — `ms-usuario`, `ms-catalogo`, `ms-cupones`
2. **Dependen de la base** — `ms-inventario`, `ms-autentificacion`
3. **Logística** — `ms-bodega`, `ms-sucursal`
4. **Compra** — `ms-carro` → `ms-pedidos` → `ms-envio`
5. **Independientes** — `ms-soporte`, `ms-traslado`
6. **Por último** — `api-gateway`

Para levantar un servicio individual (ejemplo con `ms-catalogo`):

```bash
cd ms-catalogo
./mvnw spring-boot:run        # Linux/Mac
.\mvnw.cmd spring-boot:run    # Windows (PowerShell)
```

Una vez todo arriba, las peticiones se hacen contra el gateway:

```
GET http://localhost:8080/api/v1/productos
GET http://localhost:8080/api/v1/pedidos
POST http://localhost:8080/api/v1/autentificacion/login
```

### Ejecutar tests con cobertura (JaCoCo)

```bash
cd <servicio>
./mvnw test
# El reporte queda en: target/site/jacoco/index.html
```

---

## 🌐 Configuración del API Gateway

El gateway (`IartSz/BookPoint-API`) centraliza el enrutamiento. La configuración real vive en su propio `application.yml`; a continuación, la tabla consolidada de rutas declaradas por cada microservicio:

| Ruta (predicate `Path`)         | Destino (`uri`)         | Servicio            |
| ------------------------------- | ----------------------- | ------------------- |
| `/api/v1/usuarios/**`           | `http://localhost:8083` | ms-usuario          |
| `/api/v1/autentificacion/**`    | `http://localhost:8094` | ms-autentificacion  |
| `/api/v1/carrito/**`            | `http://localhost:8082` | ms-carro            |
| `/api/v1/cupones/**`            | `http://localhost:8085` | ms-cupones          |
| `/api/v1/catalogo/**`, `/productos/**`, `/categoria/**`, `/resenias/**` | `http://localhost:8090` | ms-catalogo |
| `/api/v1/inventario/**`         | `http://localhost:8091` | ms-inventario       |
| `/api/v1/sucursales/**`         | `http://localhost:8092` | ms-sucursal         |
| `/api/v1/bodega/**`             | `http://localhost:8093` | ms-bodega           |
| `/api/v1/pedidos/**`            | `http://localhost:8081` | ms-pedidos          |
| `/api/v1/envios/**`             | `http://localhost:8095` | ms-envio            |
| `/api/v1/soporte/**`            | `http://localhost:8084` | ms-soporte          |
| `/api/v1/traslados/**`          | `http://localhost:8088` | ms-traslado         |

> ⚠️ **Recordatorio de configuración:** en Spring Cloud Gateway la clave `routes:` debe ir anidada bajo `spring.cloud.gateway.mvc:` (o `webflux:`). Si queda al nivel raíz, las rutas se ignoran **sin lanzar ningún error de arranque**.

---

## 🔄 Trabajar con submódulos en el día a día

**Traer los últimos cambios del paraguas y de todos los submódulos:**

```bash
git pull
git submodule update --init --recursive
```

**Actualizar los submódulos a la última versión de su rama remota:**

```bash
git submodule update --remote --merge
git add .
git commit -m "Actualizar punteros de submódulos"
git push
```

**Trabajar dentro de un submódulo** (por ejemplo, corregir algo en `ms-cupones`):

```bash
cd ms-cupones
git checkout master          # los submódulos suelen quedar en HEAD detached
# ...editar, commit y push como en cualquier repo...
git add . && git commit -m "fix: ..." && git push

# Volver al paraguas y registrar el nuevo puntero
cd ..
git add ms-cupones
git commit -m "Actualizar ms-cupones"
git push
```

> 💡 Tras un `git submodule update --remote`, el submódulo queda en *detached HEAD*. Haz `git checkout master` (o `main`) dentro de la carpeta antes de empezar a trabajar.

---

## 📐 Convenciones del proyecto

- **Prefijo de API:** todos los endpoints cuelgan de `/api/v1`.
- **Acceso:** siempre vía gateway (`localhost:8080`) en lugar del puerto directo del servicio.
- **HATEOAS:** las claves embebidas se derivan del nombre de la clase (ej. `CuponDescuento` → `cuponDescuentoList`). Tenerlo presente al escribir asserts de tests.
- **Tests:**
  - Unitarios → `@ExtendWith(MockitoExtension.class)` con `@Mock` / `@InjectMocks`.
  - Integración → `@SpringBootTest` + `@AutoConfigureMockMvc` + `@ActiveProfiles("test")`.
  - Las llamadas `RestTemplate` a otros servicios se mockean.
- **Perfil de test:** base de datos H2 en memoria; no requiere MySQL.

---

## 👥 Equipo

| Integrante (GitHub) | Servicios a cargo                                                       |
| ------------------- | ---------------------------------------------------------------------- |
| **IartSz**          | API Gateway, Usuario, Carro, Cupones, Pedidos                          |
| **dapicarte**       | Autentificación, Catálogo, Inventario, Sucursal, Bodega, Envío         |
| **Maxwell-RT**      | Soporte, Traslado                                                      |

---

## 📌 Pendientes y notas

- **Ruta de `ms-traslado`:** el repositorio `Trasladar` (puerto `8088`) no documenta su ruta base; aquí se asume `/api/v1/traslados`. **Confirmar** con el predicate real del gateway.
- **Puerto de `ms-pedidos`:** el README de `BookPoint-pedidos` mezcla `8081` y `8093` en distintas secciones. El puerto correcto es **`8081`** (lo confirma `ms-envio`, que lo consulta en `8081`); `8093` corresponde a `ms-bodega`.
- **`ms-direccion`:** el README de `ms-pedidos` menciona un `ms-direccion`, pero no existe como repositorio independiente. Las direcciones se manejan dentro de los servicios de carro/pedido/envío.
- **Versiones de Java mixtas:** los servicios de IartSz declaran Java 17+ y los de dapicarte Java 24. Verificar que el entorno de despliegue soporte la versión más alta.

---

*Proyecto **BookPoint** — Arquitectura de microservicios con Spring Boot y Spring Cloud Gateway.*
