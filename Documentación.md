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


# Diagrama de Clases (Mermaid)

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
    
        class EstadoUsuario {
                String nombre 
        }
    
        %% --- Pedidos ---
        class Pedido {
                BigDecimal precio 
                LocalDateTime fechaHora 
                String observaciones 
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
        Usuario "*" -- "1" EstadoUsuario : estado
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

# Diagramas de Casos de Uso

## Actores
* Administrador
* Usuario

### Administrador

![Casos de Uso Administrador](https://github.com/SymbiontZ/iw2025-2026-ESIFOOD/blob/main/docs/caso_uso_admin_v02.png)

# Descripción de Casos de Uso

## Consideraciones generales

El sistema distingue dos actores principales: **Administrador** y **Usuario**.  
La mayoría de los casos de uso requieren que el actor esté **previamente autenticado**, garantizando que cada uno acceda únicamente a las funcionalidades que le corresponden y protegiendo la integridad de los datos.

### Excepciones (no requieren autenticación)
- **Crear Usuario (Usuario)**: permite el registro inicial en el sistema.
- **Mostrar Producto (Usuario)**: permite consultar el catálogo público de productos.

Todos los demás casos de uso **sí requieren autenticación**.

Los bloques “Gestionar Usuario”, “Gestionar Pedido”, “Gestionar Producto”, etc., presentes en los diagramas, **no representan casos de uso**, sino agrupaciones funcionales para mejorar la legibilidad.

---

# Casos de Uso – Administrador

## Caso de Uso: Crear Usuario

**Actor:** Administrador  

**Descripción:**  
Permite al administrador crear nuevos usuarios en el sistema, indicando datos como nombre, email, teléfono, dirección, tipo de usuario y estado. El sistema valida la información y registra al usuario como activo.

---

## Caso de Uso: Modificar Usuario

**Actor:** Administrador  

**Descripción:**  
Permite modificar la información de un usuario existente, incluyendo sus datos personales, tipo de usuario o estado dentro del sistema.

---

## Caso de Uso: Mostrar Usuario

**Actor:** Administrador  

**Descripción:**  
Permite consultar la información completa de los usuarios registrados en el sistema sin realizar modificaciones.

---

## Caso de Uso: Eliminar Usuario

**Actor:** Administrador  

**Descripción:**  
Permite eliminar o desactivar usuarios que ya no deben tener acceso al sistema.

---

## Caso de Uso: Crear Ingrediente

**Actor:** Administrador  

**Descripción:**  
Permite crear nuevos ingredientes indicando su nombre, stock y precio, que posteriormente podrán formar parte de productos.

---

## Caso de Uso: Modificar Ingrediente

**Actor:** Administrador  

**Descripción:**  
Permite modificar los datos de un ingrediente existente, como el stock o el precio.

---

## Caso de Uso: Mostrar Ingrediente

**Actor:** Administrador  

**Descripción:**  
Permite consultar la información de los ingredientes registrados en el sistema.

---

## Caso de Uso: Eliminar Ingrediente

**Actor:** Administrador  

**Descripción:**  
Permite eliminar ingredientes que ya no se utilicen, manteniendo el inventario actualizado.

---

## Caso de Uso: Crear Producto

**Actor:** Administrador  

**Descripción:**  
Permite crear nuevos productos (simples o menús), indicando nombre, descripción, precio, disponibilidad, imagen e ingredientes asociados.

---

## Caso de Uso: Modificar Producto

**Actor:** Administrador  

**Descripción:**  
Permite modificar la información de un producto existente para actualizar su composición, precio o disponibilidad.

---

## Caso de Uso: Mostrar Producto (Administrador)

**Actor:** Administrador  

**Descripción:**  
Permite consultar el catálogo completo de productos registrados en el sistema, con acceso a toda su información.

---

## Caso de Uso: Eliminar Producto

**Actor:** Administrador  

**Descripción:**  
Permite eliminar productos que ya no formen parte de la oferta del sistema.

---

## Caso de Uso: Mostrar Pedido (Administrador)

**Actor:** Administrador  

**Descripción:**  
Permite consultar cualquier pedido del sistema, incluyendo el usuario que lo realizó, su estado, las líneas de pedido asociadas y el historial de actualizaciones del pedido.

---

## Caso de Uso: Modificar Pedido

**Actor:** Administrador  

**Descripción:**  
Permite modificar el estado de un pedido y registrar cambios en su historial, gestionando el ciclo de vida del pedido.

---

## Caso de Uso: Mostrar Establecimiento

**Actor:** Administrador  

**Descripción:**  
Permite consultar la información de los establecimientos registrados en el sistema.

---

## Caso de Uso: Modificar Establecimiento

**Actor:** Administrador  

**Descripción:**  
Permite modificar los datos de un establecimiento existente.

---

# Casos de Uso – Usuario

## Caso de Uso: Crear Usuario (Registro)

**Actor:** Usuario (no autenticado)  

**Descripción:**  
Permite a un usuario registrarse por primera vez en el sistema introduciendo sus datos personales. El sistema valida la información y crea la cuenta para permitir el acceso posterior.

---

## Caso de Uso: Modificar Usuario

**Actor:** Usuario (autenticado)  

**Descripción:**  
Permite al usuario modificar sus propios datos personales, manteniendo actualizada su información en el sistema.

---

## Caso de Uso: Mostrar Usuario

**Actor:** Usuario (autenticado)  

**Descripción:**  
Permite al usuario consultar su propia información registrada en el sistema sin modificarla.

---

## Caso de Uso: Mostrar Producto (Usuario)

**Actor:** Usuario (no autenticado)  

**Descripción:**  
Permite consultar el catálogo público de productos. El sistema muestra una **lista de productos** con su información principal: nombre, descripción, precio, disponibilidad e imagen (si existe).

---

## Caso de Uso: Crear Pedido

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

## Caso de Uso: Mostrar Pedido (Usuario)

**Actor:** Usuario (autenticado)  

**Descripción:**  
Permite al usuario consultar **únicamente sus propios pedidos**. El sistema muestra:
- Información general del pedido (precio total, fecha/hora y estado)
- Las líneas de pedido asociadas
- El historial de pedidos realizados
- Los pedidos pendientes  

Este caso de uso es distinto al del administrador, ya que el usuario no puede acceder a pedidos de otros usuarios.

---

## Caso de Uso: Cancelar Pedido

**Actor:** Usuario (autenticado)  

**Descripción:**  
Permite al usuario cancelar un pedido propio siempre que el estado del mismo lo permita. El sistema actualiza el estado del pedido y registra el cambio correspondiente.





