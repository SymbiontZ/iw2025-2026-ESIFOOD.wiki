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
                boolean estaDisponible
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




