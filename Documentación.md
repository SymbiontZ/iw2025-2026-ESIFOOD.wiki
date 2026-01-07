# 1) Plan de Proyecto

A continuación, vamos a definir los roles de nuestro equipo, los hitos a seguir, la frecuencia de las reuniones y las herramientas que vamos a utilizar.

## 1.1) Roles del Equipo

- **Antonio González de los Santos**: Programador, Scrum Master, Tester
- **Fabio Roberto Rojas**: Programador, Diseñador de Interfaz, Administrador de Sistemas y Arquitecto Software
- **Juan Manuel Caucelo Rodríguez**: Programador, Analista, Product Owner

## 1.2) Frecuencia de Reuniones

Al menos una vez a la semana, en caso de encontrar errores o buscar soluciones se abre la posibilidad de que ocurran con más frecuencia.

## 1.3) Herramientas

### 1.3.1) Herramientas de gestión y documentación.

Utilizaremos Github tanto como para almacenar el código fuente y hacer un seguimiento del mismo, como para documentar nuestro proyecto usando el apartado _Wiki_

### 1.3.2) Herramientas de comunicación.

Utilizaremos _Discord_ para las reuniones telemáticas y _WhatsApp_ como mensajería rápida.

### 1.3.3) Herramientas de diseño y modelado.

Para el diseño de interfaz, mockups, ..., usaremos _Balsamiq_.
Para el modelado, diagramas de analisis, usaremos _MermaidJS_.

### 1.3.4) Herramientas de desarrollo.

Como gestor del proyecto usaremos _Apache Maven_ que nos permite construirlo, gestinar las dependencias, documentarlo, hacer pruebas y desplegar la aplicación, y como entorno de desarrollo usaremos _VSCode_ con extensiones de Java.

Los frameworks a utilizar serán Spring y Vaadin.


## 1.4) Hitos / Milestones

| Hito   | Descripción     | Fecha |
|--------|-----------------------------|---------------|
| Hito 0 | Entrega de Plan de proyecto | 16 de Octubre | 
| Hito 1 | Diagramas de análisis y casos de uso | 26 de Octubre |
| Hito 2 | Diseño y creación de la base de datos | 28 de Octubre |
| Hito 3 | Conexión y pruebas de la BD con el backend | 3 de Noviembre |
| Hito 4 | Interfaz de pedidos básica | 8 de Noviembre |
| Hito 5 | Módulos de autenticación y login | 15 de Noviembre |
| Hito 6 | Interfaz de empleados básica | 22 de Noviembre |
| Hito 7 | Módulos de toma de pedidos y cobro multimétodo | 4 de Diciembre |
| Hito 8 | Módulos de gestión y control de estado de pedidos | 12 de Diciembre |
| Hito 9 | Ampliación de tests y revisión de código | 18 de Diciembre |
| Hito 10 | Módulos de análisis de negocio (estadísticas, KPIs) | 25 de Diciembre |
| Hito 11 | Documentación técnica y despliegue final | 3 de Enero |  
| Hito Final | Entrega del proyecto y defensa obligatoria | 8 de enero |

# 2) Analisis

## 2.1) Diagrama de Clases (Mermaid)

```mermaid
classDiagram 
        direction LR

        %% ==== DEFINICIÓN DE CLASES ====
    
        %% --- Usuarios ---
        class Usuario {
                String nombre 
                String email
                String telefono 
                String direccion
                Boolean esActivo
        }
        class TipoUsuario {
                String nombre 
        }

    
        %% --- Pedidos ---
        class Pedido {
                BigDecimal precio 
                LocalDateTime fechaHora 
                String observaciones 
                Boolean esRecogida
        }
        class EstadoPedido {
                String nombre 
        }
        class ActualizacionPedido {
                DateTime fechaHora 
                String comentario 
        }
        class LineaPedido {
                BigDecimal precio_u 
                BigDecimal subtotal 
                Integer cantidad 
        }
    
        %% --- Productos y Menús ---
        class Producto {
                String nombre 
                String descripcion
                BigDecimal precio 
                boolean disponible
                String imagen_url
        }
        class Simple {
        }
        class Menu {
        }
        class TipoProducto {
                String nombre 
        }
        class Ingrediente {
                String nombre 
                Integer stock 
                BigDecimal precio
        }
    
        %% --- Establecimientos ---
        class Establecimiento {
                String nombre 
                String direccion 
        }
    
        %% ==== RELACIONES ====
    
        %% --- Usuario ---
        Usuario "*" -- "1" TipoUsuario : tipo
        Usuario "1" -- "*" Pedido : realiza
    
        %% --- Pedido ---
        Pedido "1" -- "*" LineaPedido : contiene
        Pedido "1" -- "*" ActualizacionPedido : tiene_historial
        EstadoPedido "1" -- "*" ActualizacionPedido : aparece_en
    
        %% --- Productos ---
        Producto <|-- Menu
        Producto <|-- Simple
        Simple "*" --o "1" Menu : compuesto_por
        Producto "1" -- "*" LineaPedido : aparece_en
        Producto "*" -- "*" Ingrediente : usa
        Simple "*" -- "1" TipoProducto : pertenece_a
```

## 2.2) Diagramas de Casos de Uso

### 2.2.1) Actores
* Administrador
* Usuario

### 2.2.2)Administrador

![Casos de Uso Administrador](https://github.com/SymbiontZ/iw2025-2026-ESIFOOD/blob/main/docs/caso_uso_admin_v02.png)

### 2.2.3)Usuario

![Casos de Uso Usuario](https://github.com/SymbiontZ/iw2025-2026-ESIFOOD/blob/main/docs/caso_uso_usuario_v01.png)

## 2.3) Descripción de Casos de Uso

### 2.3.1) Consideraciones generales

El sistema distingue dos actores principales: **Administrador** y **Usuario**.  
La mayoría de los casos de uso requieren que el actor esté **previamente autenticado**, garantizando que cada uno acceda únicamente a las funcionalidades que le corresponden y protegiendo la integridad de los datos.

**Excepciones (no requieren autenticación)**
- **Crear Usuario (Usuario)**: permite el registro inicial en el sistema.
- **Mostrar Producto (Usuario)**: permite consultar el catálogo público de productos.

Todos los demás casos de uso **sí requieren autenticación**.

Los bloques “Gestionar Usuario”, “Gestionar Pedido”, “Gestionar Producto”, etc., presentes en los diagramas, **no representan casos de uso**, sino agrupaciones funcionales para mejorar la legibilidad.

---

### 2.3.2) Casos de Uso – Administrador

**Caso de Uso: Crear Usuario**

**Actor:** Administrador  

**Descripción:**  
Permite al administrador crear nuevos usuarios en el sistema, indicando datos como nombre, email, teléfono, dirección, tipo de usuario y estado. El sistema valida la información y registra al usuario como activo.

---

**Caso de Uso: Modificar Usuario**

**Actor:** Administrador  

**Descripción:**  
Permite modificar la información de un usuario existente, incluyendo sus datos personales, tipo de usuario o estado dentro del sistema.

---

**Caso de Uso: Mostrar Usuario**

**Actor:** Administrador  

**Descripción:**  
Permite consultar la información completa de los usuarios registrados en el sistema sin realizar modificaciones.

---

**Caso de Uso: Eliminar Usuario**

**Actor:** Administrador  

**Descripción:**  
Permite eliminar o desactivar usuarios que ya no deben tener acceso al sistema.

---

**Caso de Uso: Crear Ingrediente**

**Actor:** Administrador  

**Descripción:**  
Permite crear nuevos ingredientes indicando su nombre, stock y precio, que posteriormente podrán formar parte de productos.

---

**Caso de Uso: Modificar Ingrediente**

**Actor:** Administrador  

**Descripción:**  
Permite modificar los datos de un ingrediente existente, como el stock o el precio.

---

**Caso de Uso: Mostrar Ingrediente**

**Actor:** Administrador  

**Descripción:**  
Permite consultar la información de los ingredientes registrados en el sistema.

---

**Caso de Uso: Eliminar Ingrediente**

**Actor:** Administrador  

**Descripción:**  
Permite eliminar ingredientes que ya no se utilicen, manteniendo el inventario actualizado.

---

**Caso de Uso: Crear Producto**

**Actor:** Administrador  

**Descripción:**  
Permite crear nuevos productos (simples o menús), indicando nombre, descripción, precio, disponibilidad, imagen e ingredientes asociados.

---

**Caso de Uso: Modificar Producto**

**Actor:** Administrador  

**Descripción:**  
Permite modificar la información de un producto existente para actualizar su composición, precio o disponibilidad.

---

**Caso de Uso: Mostrar Producto (Administrador)**

**Actor:** Administrador  

**Descripción:**  
Permite consultar el catálogo completo de productos registrados en el sistema, con acceso a toda su información.

---

**Caso de Uso: Eliminar Producto**

**Actor:** Administrador  

**Descripción:**  
Permite eliminar productos que ya no formen parte de la oferta del sistema.

---

**Caso de Uso: Mostrar Pedido (Administrador)**

**Actor:** Administrador  

**Descripción:**  
Permite consultar cualquier pedido del sistema, incluyendo el usuario que lo realizó, su estado, las líneas de pedido asociadas y el historial de actualizaciones del pedido.

---

**Caso de Uso: Modificar Pedido**

**Actor:** Administrador  

**Descripción:**  
Permite modificar el estado de un pedido y registrar cambios en su historial, gestionando el ciclo de vida del pedido.

---

**Caso de Uso: Mostrar Establecimiento**

**Actor:** Administrador  

**Descripción:**  
Permite consultar la información de los establecimientos registrados en el sistema.

---

**Caso de Uso: Modificar Establecimiento**

**Actor:** Administrador  

**Descripción:**  
Permite modificar los datos de un establecimiento existente.

---

### 2.3.3) Casos de Uso – Usuario

**Caso de Uso: Crear Usuario (Registro)**

**Actor:** Usuario (no autenticado)  

**Descripción:**  
Permite a un usuario registrarse por primera vez en el sistema introduciendo sus datos personales. El sistema valida la información y crea la cuenta para permitir el acceso posterior.

---

**Caso de Uso: Modificar Usuario**

**Actor:** Usuario (autenticado)  

**Descripción:**  
Permite al usuario modificar sus propios datos personales, manteniendo actualizada su información en el sistema.

---

**Caso de Uso: Mostrar Usuario**

**Actor:** Usuario (autenticado)  

**Descripción:**  
Permite al usuario consultar su propia información registrada en el sistema sin modificarla.

---

**Caso de Uso: Mostrar Producto (Usuario)**

**Actor:** Usuario (no autenticado)  

**Descripción:**  
Permite consultar el catálogo público de productos. El sistema muestra una **lista de productos** con su información principal: nombre, descripción, precio, disponibilidad e imagen (si existe).

---

**Caso de Uso: Crear Pedido**

**Actor:** Usuario (autenticado)  

**Relación:** **Incluye → Mostrar Producto**  

**Descripción:**  
Permite al usuario crear un nuevo pedido seleccionando productos del catálogo. Durante este proceso, el sistema genera automáticamente una o varias **Líneas de Pedido**, donde se almacena:
- Producto seleccionado  
- Cantidad  
- Precio unitario  
- Subtotal  

El pedido queda asociado al usuario que lo realiza y se registra con su fecha y hora de creación.

---

**Caso de Uso: Mostrar Pedido (Usuario)**

**Actor:** Usuario (autenticado)  

**Descripción:**  
Permite al usuario consultar **únicamente sus propios pedidos**. El sistema muestra:
- Información general del pedido (precio total, fecha/hora y estado)
- Las líneas de pedido asociadas
- El historial de pedidos realizados
- Los pedidos pendientes  

Este caso de uso es distinto al del administrador, ya que el usuario no puede acceder a pedidos de otros usuarios.

---

**Caso de Uso: Cancelar Pedido**

**Actor:** Usuario (autenticado)  

**Descripción:**  
Permite al usuario cancelar un pedido propio siempre que el estado del mismo lo permita. El sistema actualiza el estado del pedido y registra el cambio correspondiente.

# 3) Diseño y Construcción

## 3.1) Enfoque arquitectónico general

El sistema se ha diseñado siguiendo una **arquitectura por capas**, separando claramente la lógica de presentación, la lógica de negocio y el acceso a datos. Esta aproximación mejora la mantenibilidad, escalabilidad y testabilidad del sistema, y se ajusta a las buenas prácticas promovidas por Spring Boot y la asignatura de Ingeniería Web.

La aplicación se divide en dos grandes bloques principales:

- **Backend**, implementado con **Spring Boot**, responsable de la lógica de negocio, la persistencia de datos y el control transaccional.
- **Frontend**, desarrollado con **Vaadin**, que actúa como capa de presentación e interactúa directamente con los servicios del backend.

Además, se ha optado por una **organización del código por dominios funcionales**, de forma que cada área principal del sistema agrupa sus propios modelos, servicios y repositorios.

---

## 3.2) Organización del proyecto

### 3.2.1) Estructura general

El proyecto sigue la estructura estándar de un proyecto Maven con Spring Boot:

- `src/main/java`: código fuente del backend.
- `src/main/resources`: recursos de configuración.
- `frontend/`: código de la interfaz Vaadin.
- `docs/`: documentación del proyecto.
- `.github/`: configuración del repositorio.
- `src/test`: pruebas automáticas.

El punto de entrada de la aplicación es la clase `EsiFoodApplication.java`, desde la cual se inicializa el contexto de Spring y el resto de componentes del sistema.

---

### 3.2.2) Organización por dominios

Dentro del paquete principal `es.uca.esifoodteam`, el código se organiza por **dominios funcionales**, reflejando los principales conceptos del sistema:

- `usuarios`
- `pedidos`
- `productos`
- `cart`
- `admin`
- `establecimientos`
- `home`
- `common`

Cada dominio contiene sus propias clases de modelo, servicios, repositorios y vistas Vaadin, evitando dependencias innecesarias entre módulos y facilitando el mantenimiento y evolución del sistema.

---

## 3.3) Backend: diseño por capas con Spring Boot

El backend sigue una arquitectura clásica de **tres capas**:

### 3.3.1) Capa de persistencia (Model / Repository)

La capa de persistencia está formada por **entidades JPA** que representan el modelo de datos y por repositorios Spring Data JPA encargados del acceso a la base de datos.

Las entidades están correctamente anotadas con:
- `@Entity` y `@Table`
- Relaciones `@OneToMany`, `@ManyToOne` y `@ManyToMany`
- Estrategias de herencia (`@Inheritance(strategy = JOINED)` en la jerarquía de productos)

Entre las entidades principales se encuentran:
- `Usuario` y `TipoUsuario`
- `Pedido`, `LineaPedido`, `EstadoPedido` y `ActualizacionPedido`
- `Producto`, `Simple`, `Menu`, `Ingrediente` y `TipoProducto`

Se han modelado relaciones reales del dominio, como:
- Un usuario puede realizar varios pedidos.
- Un pedido contiene múltiples líneas.
- Los productos pueden estar compuestos por ingredientes.
- Los menús reutilizan productos simples.

Asimismo, se ha incorporado **auditoría automática** mediante `AuditingEntityListener`, permitiendo registrar fechas de creación y modificación, así como el usuario responsable de los cambios.

---

### 3.3.2) Capa de servicios (Service)

La **lógica de negocio** se centraliza en la capa de servicios, anotada con `@Service`. Esta capa actúa como intermediaria entre la interfaz Vaadin y la capa de persistencia.

Por ejemplo, el servicio `UsuarioService`:
- Implementa validaciones de negocio (emails y teléfonos duplicados).
- Controla el estado activo/inactivo de los usuarios.
- Gestiona transacciones mediante `@Transactional`.
- Incorpora consideraciones de **protección de datos (RGPD)**, evitando almacenar información sensible en los campos de auditoría y permitiendo la anonimización de usuarios.

El servicio `PedidoService`:
- Centraliza la creación y actualización de pedidos.
- Gestiona automáticamente fechas y estados.
- Permite consultar pedidos por usuario, estado o rango temporal.

Esta separación favorece la reutilización de la lógica de negocio, evita duplicación de código y facilita futuras pruebas unitarias.

---

### 3.3.3) Capa de presentación (Vaadin)

La capa de presentación está implementada con **Vaadin**, siguiendo un enfoque por capas:

- **Vistas**: componentes visuales y pantallas de la aplicación.
- **Servicios**: inyectados mediante Spring para acceder a la lógica de negocio.
- **Rutas**: definidas en archivos como `routes.tsx` y `layouts.json`.

El código del frontend se encuentra en el directorio `frontend/`, donde se distinguen:
- Archivos de configuración (`vaadin.ts`, `vaadin-react.tsx`)
- Definición de rutas de navegación
- Estilos CSS (`styles/`)
- Recursos generados automáticamente por Vaadin

Este enfoque permite un desarrollo integrado frontend-backend sin necesidad de una API REST explícita, reduciendo la complejidad del sistema.

---

## 3.4) Modelo de datos y diseño de clases

El diseño del modelo de datos se ha realizado siguiendo principios de **normalización** y **coherencia semántica**, reflejados en el diagrama de clases del sistema.

Aspectos destacados del diseño:
- Uso de herencia para representar distintos tipos de productos.
- Separación explícita de estados (`EstadoPedido`, `TipoUsuario`).
- Registro del historial de cambios de los pedidos mediante `ActualizacionPedido`.
- Uso de entidades intermedias como `LineaPedido` para representar relaciones complejas.

El diagrama de clases permite visualizar de forma clara las relaciones entre usuarios, pedidos y productos, facilitando tanto el desarrollo como el mantenimiento del sistema.

---

## 3.5) Wireframes

Utilizando la herramienta Balsamiq hemos realizado los siguientes [wireframes](https://github.com/SymbiontZ/iw2025-2026-ESIFOOD/blob/main/docs/wireframe.pdf)

---

## 3.6) Construcción y empaquetado

El proyecto se construye utilizando **Apache Maven**, que se encarga de:

- La gestión de dependencias.
- La compilación del código.
- La ejecución de pruebas.
- La generación del artefacto final.

Como resultado del proceso de construcción se obtiene un **fichero JAR ejecutable**, que incluye tanto el backend como la interfaz Vaadin, permitiendo desplegar la aplicación de forma sencilla en cualquier entorno compatible con Java.

---

## 3.7) Decisiones de diseño relevantes

Entre las principales decisiones de diseño adoptadas destacan:

- Organización del código por dominios funcionales.
- Centralización de la lógica de negocio en servicios.
- Integración directa de Vaadin con Spring Boot.
- Inclusión de auditoría y consideraciones RGPD desde el diseño inicial.
- Modelado explícito del ciclo de vida de los pedidos.

Estas decisiones han permitido construir un sistema modular, extensible y alineado con los objetivos del proyecto.


# 4) Pruebas

En el proyecto se han implementado pruebas automáticas unitarias e integraciones siguiendo la metodología y objetivos descritos en el documento de la asignatura, de forma que se valida tanto la lógica interna de los servicios (sin depender de infraestructura) como el comportamiento conjunto de los componentes principales (servicios + repositorios + base de datos). La estrategia seguida separa claramente ambos niveles: por un lado, las pruebas unitarias se centran en comprobar reglas de negocio y flujos de decisión dentro de servicios como PedidoService, ProductoService y UsuarioService, utilizando dobles (mocks) para aislar la clase bajo prueba; por otro lado, las pruebas de integración se ejecutan sobre un contexto real de Spring Boot con base de datos embebida (H2 en memoria), verificando que las consultas de repositorio, la persistencia JPA y el comportamiento transaccional funcionan correctamente de extremo a extremo. Todas las pruebas se ejecutan automáticamente mediante Maven (mvn clean verify), integrándose en el ciclo de construcción del proyecto y permitiendo detectar regresiones de forma temprana.

## 4.1) Pruebas unitarias (JUnit 5 + Mockito)

Las pruebas unitarias se han implementado usando JUnit 5 y Mockito, aislando dependencias externas (repositorios) para centrarse únicamente en la lógica del servicio. Para ello se utiliza la extensión de Mockito y la inyección automática del servicio real con dependencias simuladas:

```test
@ExtendWith(org.mockito.junit.jupiter.MockitoExtension.class)
class PedidoServiceTest {

    @Mock PedidoRepository pedidoRepository;
    @InjectMocks PedidoService pedidoService;

    ...
}
```

Explicación:

- @Mock crea un doble del PedidoRepository, evitando el acceso a base de datos.

- @InjectMocks construye PedidoService e inyecta el mock automáticamente.

- Con esto se prueba únicamente el comportamiento del servicio, sin infraestructura real.

### 4.1.1) Caso 1: asignación automática de fechaHora en creación de pedidos

En PedidoService.create(...) existe una regla de negocio: si el pedido llega sin fecha, el sistema la asigna automáticamente con LocalDateTime.now(). Esto se valida con una prueba unitaria:

```test
@Test
void create_setsFechaHoraWhenNull_andSaves() {
    Pedido pedido = new Pedido();
    pedido.setEstado(new EstadoPedido("CREADO"));
    pedido.setUsuario(mock(Usuario.class));
    pedido.setPrecio(new BigDecimal("10.00"));
    pedido.setFechaHora(null);

    when(pedidoRepository.save(any(Pedido.class))).thenAnswer(inv -> inv.getArgument(0));

    Pedido saved = pedidoService.create(pedido);

    assertNotNull(saved.getFechaHora(), "Debe asignar fechaHora si viene null");
    verify(pedidoRepository).save(pedido);
}
```

Explicación:

- Se crea un Pedido con fechaHora = null.

- El repositorio se simula para devolver el mismo objeto guardado.

- Se comprueba que tras create(...) la fecha ya no es null.

- Con verify(...) se confirma que el servicio persiste el pedido.

### 4.1.2) Caso 2: actualización de campos y persistencia

La lógica de update(id, datos) se prueba verificando que los campos se actualizan sobre el pedido existente y se llama a save(...):

```test
@Test
void update_updatesFields_andSaves() {
    Long id = 7L;

    Pedido existente = new Pedido();
    existente.setId(id);
    existente.setEstado(new EstadoPedido("CREADO"));
    existente.setUsuario(mock(Usuario.class));
    existente.setPrecio(new BigDecimal("5.00"));
    existente.setFechaHora(LocalDateTime.of(2025, 1, 1, 10, 0));
    existente.setObservaciones("old");

    Pedido datos = new Pedido();
    datos.setEstado(new EstadoPedido("PAGADO"));
    datos.setUsuario(mock(Usuario.class));
    datos.setPrecio(new BigDecimal("12.50"));
    datos.setFechaHora(LocalDateTime.of(2025, 2, 2, 12, 0));
    datos.setObservaciones("new");

    when(pedidoRepository.findById(id)).thenReturn(Optional.of(existente));
    when(pedidoRepository.save(any(Pedido.class))).thenAnswer(inv -> inv.getArgument(0));

    Pedido actualizado = pedidoService.update(id, datos);

    assertEquals("PAGADO", actualizado.getEstado().getNombre());
    assertEquals(new BigDecimal("12.50"), actualizado.getPrecio());
    assertEquals(LocalDateTime.of(2025, 2, 2, 12, 0), actualizado.getFechaHora());
    assertEquals("new", actualizado.getObservaciones());
    verify(pedidoRepository).save(existente);
}
```

### 4.1.3) Caso 3: control de error cuando el recurso no existe

```test
@Test
void update_throwsWhenPedidoNotFound() {
    Long id = 404L;
    when(pedidoRepository.findById(id)).thenReturn(Optional.empty());

    RuntimeException ex = assertThrows(RuntimeException.class, () -> pedidoService.update(id, new Pedido()));
    assertTrue(ex.getMessage().toLowerCase().contains("no encontrado"));
}
```

Este caso garantiza que el servicio gestiona correctamente situaciones de error y evita estados inconsistentes.

## 4.2) Pruebas de integración (Spring Boot + H2 + JPA)

Además de las unitarias, se han implementado pruebas de integración que levantan el contexto real del sistema, con repositorios verdaderos y una base de datos embebida H2, configurada mediante un perfil de test:

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:esifoodtest;MODE=PostgreSQL;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE
  jpa:
    hibernate:
      ddl-auto: create-drop
```

Estas pruebas permiten validar relaciones JPA, consultas derivadas y comportamiento transaccional en un entorno controlado y reproducible.

### 4.2.1) Pruebas de flujo completo (FlowIT)

Se incluyen pruebas de tipo end-to-end que validan el flujo completo de creación y persistencia de entidades mediante servicios reales, comprobando que:

- Los datos se guardan correctamente en la base de datos.

- Se aplican reglas de negocio (como asignación automática de fechas).

- Las relaciones entre entidades funcionan correctamente.

## 4.3) Ejecución automática

Todas las pruebas se ejecutan automáticamente dentro del ciclo de construcción del proyecto mediante Maven:

```bash
mvn clean verify
```

Esto asegura que tanto las pruebas unitarias como las de integración se ejecutan en cada compilación, detectando errores de forma temprana y garantizando la estabilidad del sistema.

## 4.4) Cobertura por módulos

Finalmente, la cobertura de pruebas se distribuye de forma coherente entre los módulos principales del sistema:

- **Módulo de Pedidos**
Incluye pruebas unitarias del PedidoService, verificando reglas de negocio como creación, actualización y control de errores, así como pruebas de integración que validan la persistencia y el flujo completo de creación de pedidos.

- **Módulo de Usuarios**
Se han desarrollado pruebas unitarias del UsuarioService que cubren validaciones de duplicados, actualización de datos y gestión del estado activo/inactivo, garantizando el cumplimiento de las reglas de negocio definidas.

- **Módulo de Productos**
Se incluyen pruebas unitarias del ProductoService para validar búsquedas, disponibilidad y persistencia, además de pruebas de integración sobre ProductoRepository que verifican consultas por nombre, tipo y disponibilidad.

Esta distribución asegura que los elementos clave del sistema están correctamente verificados tanto a nivel de lógica interna como de integración, cumpliendo con los requisitos de calidad y robustez establecidos para el proyecto.

# 5) Despliegue y Operaciones

## 5.1) Entorno de despliegue

La aplicación se despliega en **AWS Elastic Beanstalk** sobre un entorno **Windows**. Para la ejecución se utiliza **Java 21.0.6**, y el arranque del servicio se realiza a través del mecanismo estándar de Spring Boot.

El sistema se ha probado tanto en acceso **público** (mediante URL) como en escenarios con **IP privada** para entornos internos, lo que permite cubrir dos contextos habituales:
- acceso desde Internet para la demo/defensa;
- acceso interno en redes privadas (por ejemplo, entornos controlados o corporativos).

**URL de despliegue (público):**  
http://esifoodapp-env.eba-zkzipffr.us-east-1.elasticbeanstalk.com/

---

## 5.2) Configuración de la aplicación (application.yml)

La configuración de despliegue se apoya en un fichero `application.yml` orientado a producción, donde se evita “hardcodear” valores sensibles utilizando **variables de entorno**.

### 5.2.1) Puerto del servidor

El puerto HTTP del servidor se define mediante variable de entorno con un valor por defecto:

- `SERVER_PORT` (por defecto `5000`)

```yaml
server:
  port: ${SERVER_PORT:5000}
```
Esto permite que el mismo paquete `.jar` sea ejecutable en distintos entornos sin cambiar código.

### 5.2.2) Base de datos y pool de conexiones

Se utiliza **PostgreSQL gestionado en Supabase** como sistema de persistencia. La conexión a la base de datos se configura mediante **variables de entorno**, evitando incluir credenciales sensibles en el repositorio:

- `DB_URL`
- `DB_USERNAME`
- `DB_PASSWORD`
- `DB_DRIVER` (por defecto `org.postgresql.Driver`)

Además, se configura el pool de conexiones **HikariCP** para asegurar un uso eficiente de recursos y un rendimiento estable en producción:

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    driver-class-name: ${DB_DRIVER:org.postgresql.Driver}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5
      connection-timeout: 30000
      idle-timeout: 600000
      max-lifetime: 1800000
      auto-commit: true
```
## 5.2.3) Persistencia JPA

Para el acceso a datos se emplea **Hibernate/JPA** como ORM. Con el objetivo de facilitar la evolución del modelo de datos durante el desarrollo, se ha configurado la propiedad:

- `spring.jpa.hibernate.ddl-auto=update`

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: update
```

Esta configuración permite que el esquema de la base de datos se actualice automáticamente en función de las entidades definidas en el proyecto. En un entorno de producción más restrictivo, esta estrategia podría sustituirse por migraciones controladas, pero resulta adecuada para el alcance del proyecto académico, ya que facilita iteraciones rápidas durante el desarrollo.

---

## 5.2.4) Logging

Se han definido niveles de logging detallados para facilitar la depuración y el seguimiento del comportamiento de la aplicación:

```yaml
logging:
  level:
    org:
      springframework:
        web: DEBUG
        orm: DEBUG
        jdbc: DEBUG
    es.uca.esifood: DEBUG
```

Actualmente no se dispone de un sistema específico de centralización de logs; el diagnóstico de incidencias se realiza a través de la salida estándar del entorno de ejecución y la observación directa del comportamiento de la aplicación en tiempo de ejecución.

---

## 5.3) Base de datos (Supabase)

La base de datos se aloja en **Supabase** como servicio gestionado de **PostgreSQL**. La aplicación se conecta a este servicio utilizando las variables de entorno configuradas en el entorno de despliegue, lo que permite desacoplar la configuración de la base de datos del código fuente.

### 5.3.1) Poblado de datos

Para este proyecto, la base de datos se ha **poblado manualmente**, introduciendo los datos de forma individual. Este enfoque permite preparar un conjunto de datos de prueba controlado, con usuarios, roles y estados de pedido coherentes con las funcionalidades implementadas, facilitando así la validación manual del sistema durante la evaluación.

---

## 5.4) Proceso de construcción y ejecución

### 5.4.1) Ejecución de la aplicación

Durante el desarrollo o en entornos de prueba, la aplicación puede ejecutarse mediante el siguiente comando:

```bash
mvn spring-boot:run
```

Este comando compila el proyecto y arranca la aplicación utilizando la configuración definida para el entorno correspondiente.

---

### 5.4.2) Perfiles de usuario

El sistema define distintos perfiles de acceso que controlan las funcionalidades disponibles dentro de la aplicación:

- **ADMIN**: dispone de acceso a las funcionalidades de administración y gestión del sistema.
- **CLIENTE**: dispone de acceso a las funcionalidades propias del usuario final.

Estos perfiles se utilizan para gestionar la seguridad y el control de acceso a las distintas vistas y operaciones de la aplicación, garantizando que cada tipo de usuario solo pueda acceder a las funcionalidades que le corresponden.

---

## 5.5) Acceso de prueba para la evaluación

Con el objetivo de facilitar la evaluación del sistema, se han habilitado cuentas de prueba con diferentes niveles de permisos:

- **Administrador**
  - Email: `test@gmail.com`
  - Contraseña: `T7eKMYvvs?jeW`
  - Rol: `ADMIN`

- **Usuario (cliente)**
  - Email: `test3@gmail.com`
  - Contraseña: `T7eKMYvvs?jeW`
  - Rol: `CLIENTE`

Estas credenciales permiten comprobar las distintas funcionalidades del sistema según el perfil de acceso.

---

## 5.6) Automatización del despliegue (CI/CD)

El proyecto incorpora un flujo de **integración y despliegue continuo (CI/CD)** mediante **GitHub Actions**, definido en el archivo `main.yml`.

### 5.6.1) Activación del pipeline

El pipeline se ejecuta en los siguientes casos:
- al crear o publicar una **release** en GitHub;
- mediante ejecución manual (`workflow_dispatch`).

---

### 5.6.2) Construcción y análisis

Durante la ejecución del pipeline se realizan las siguientes tareas:
1. Descarga del código y configuración del entorno Maven.
2. Obtención de la versión del proyecto desde el `pom.xml`.
3. Construcción del proyecto con Maven, omitiendo la ejecución de tests.
4. Análisis estático del código mediante SonarCloud.

---

### 5.6.3) Empaquetado y publicación

Una vez generado el artefacto, el fichero `.jar` resultante se renombra a `webapp.jar` para unificar el paquete que se adjunta a la release y se utiliza posteriormente en el despliegue.

El pipeline crea un borrador de release en GitHub, adjuntando el artefacto generado.

---

### 5.6.4) Despliegue en AWS Elastic Beanstalk

Finalmente, el pipeline despliega automáticamente la aplicación en **AWS Elastic Beanstalk**, utilizando credenciales almacenadas de forma segura como **GitHub Secrets**.

Este proceso permite actualizar el entorno de ejecución de forma controlada y reproducible a partir de una versión concreta del proyecto.

---

## 5.7) Operación y mantenimiento

### 5.7.1) Estrategia de actualización

Las actualizaciones del sistema se realizan generando una nueva release en GitHub, lo que desencadena automáticamente el pipeline de construcción y despliegue. Este enfoque garantiza la trazabilidad entre versiones, código fuente y despliegues.

---

### 5.7.2) Observabilidad y estado actual

Actualmente no se dispone de un sistema específico de monitorización ni de centralización de logs. La verificación del correcto funcionamiento del sistema se realiza mediante pruebas funcionales manuales accediendo a la aplicación desplegada.

Como posibles mejoras futuras se contemplan:
- integración con sistemas de logging centralizado;
- métricas de estado y salud de la aplicación;
- mecanismos de alerta ante fallos o caídas del servicio.


