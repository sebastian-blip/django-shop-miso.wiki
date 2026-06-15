Welcome to the django-shop-miso wiki!
# Identificación de un Escenario de Modernización de Software

## Integrantes

* Nombre Integrante 1
* Nombre Integrante 2
* Nombre Integrante 3
* Nombre Integrante 4

---

# 1. Motivación

La evolución de las plataformas de comercio electrónico exige sistemas cada vez más escalables, mantenibles y capaces de integrarse con nuevos servicios digitales. Muchas aplicaciones desarrolladas bajo arquitecturas monolíticas presentan dificultades para evolucionar debido al incremento de la complejidad, el acoplamiento entre componentes y la necesidad de desplegar el sistema completo ante cualquier cambio.

Para este proyecto se seleccionó **Django SHOP**, un framework de comercio electrónico construido sobre Django que permite implementar catálogos de productos, carritos de compra, procesamiento de órdenes, pagos y mecanismos de envío.

Aunque Django SHOP posee una arquitectura modular y extensible, su despliegue tradicional se realiza como una aplicación monolítica. Esto puede dificultar la evolución independiente de ciertos componentes críticos del negocio, especialmente aquellos relacionados con el procesamiento de órdenes y la integración con servicios externos.

La modernización propuesta busca evolucionar gradualmente la aplicación hacia una arquitectura más desacoplada basada en servicios independientes, conservando la lógica de negocio existente y reduciendo los riesgos asociados a una reescritura completa.

## Tecnología origen

* Python
* Django Framework
* Django ORM
* Django REST Framework
* Arquitectura monolítica modular
* PostgreSQL/MySQL

## Estrategia de modernización

La estrategia seleccionada corresponde a una modernización incremental basada en refactorización progresiva utilizando el patrón **Strangler Fig**, permitiendo extraer funcionalidades específicas del monolito hacia nuevos servicios sin afectar el funcionamiento general de la plataforma.

---

# 2. Entendimiento del Legado

## 2.1 Tecnología Legada

La tecnología legada seleccionada es **Django SHOP**, un framework de comercio electrónico construido sobre Django.

De acuerdo con la documentación oficial del proyecto, Django SHOP fue diseñado bajo principios de extensibilidad, separación de responsabilidades y reutilización de componentes, permitiendo a cada comerciante implementar funcionalidades específicas mediante extensiones y plugins.

### Características principales

* Framework desarrollado en Python.
* Basado en Django.
* Arquitectura modular.
* Patrón MVT (Model - View - Template).
* Uso de ORM para persistencia de datos.
* Soporte para API REST.
* Sistema extensible mediante plugins.
* Soporte para catálogos de productos.
* Gestión de carritos de compra.
* Gestión de órdenes.
* Integración de pagos.
* Integración de métodos de envío.

### Principios arquitectónicos identificados

#### Single Source of Truth

La información se define una única vez y es reutilizada por los diferentes componentes del sistema.

#### Separation of Concerns

Las responsabilidades se encuentran distribuidas entre módulos especializados, facilitando el mantenimiento y la evolución.

#### Inversion of Control

Las decisiones específicas del negocio son delegadas a las implementaciones realizadas por el comerciante.

#### Feature Completeness

Las funcionalidades adicionales se implementan mediante extensiones sin modificar el núcleo del framework.

#### Minimalism

El framework proporciona únicamente las funcionalidades fundamentales para construir una solución de comercio electrónico.

---

# 2.2 Arquitectura de la Tecnología Legada

Django SHOP implementa una arquitectura basada en capas sobre Django, complementada mediante módulos especializados y plugins.

## Arquitectura General

```text
+------------------------------------------------+
|                  Cliente Web                   |
+------------------------+-----------------------+
                         |
                         v
+------------------------------------------------+
|                 URL Dispatcher                 |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|                     Views                      |
| Catalog | Cart | Checkout | Orders | Auth      |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|                  Business Layer                |
| Products | Orders | Payments | Shipping        |
| Modifiers | Search | Cascade                  |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|                     Models                     |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|                  Database ORM                  |
+------------------------------------------------+
                         |
                         v
+------------------------------------------------+
|                  Base de Datos                 |
+------------------------------------------------+
```

## Componentes identificados en el código

### Modelos

Responsables de representar las entidades del dominio y gestionar la persistencia mediante el ORM de Django.

```text
shop/models/
```

### Vistas

Implementan la lógica de presentación y exponen las funcionalidades de la aplicación.

```text
shop/views/
```

Entre las vistas identificadas se encuentran:

* Catalog
* Cart
* Checkout
* Orders
* Authentication
* Address Management

### URLs

Gestionan el enrutamiento de las solicitudes HTTP.

```text
shop/urls/
```

### Serializers

Permiten la transformación de objetos para consumo mediante APIs REST.

```text
shop/serializers/
```

### Payment

Gestiona la integración con mecanismos de pago.

```text
shop/payment/
```

### Shipping

Gestiona las estrategias de envío.

```text
shop/shipping/
```

### Search

Implementa funcionalidades de búsqueda dentro del catálogo.

```text
shop/search/
```

### Cart Modifiers

Permiten modificar dinámicamente el cálculo de costos, impuestos, descuentos y otros valores asociados al carrito.

```text
shop/modifiers/
```

### REST API

Expone funcionalidades mediante servicios REST.

```text
shop/rest/
```

## Arquitectura por Fases del Negocio

La documentación oficial identifica tres grandes etapas dentro del sistema.

### Shopping Phase

Incluye:

* Navegación del catálogo.
* Búsqueda de productos.
* Gestión del carrito.
* Aplicación de modificadores.

### Checkout Phase

Incluye:

* Gestión de direcciones.
* Selección de pagos.
* Confirmación de compra.
* Generación de órdenes.

### Fulfillment Phase

Incluye:

* Seguimiento de pedidos.
* Gestión de estados.
* Procesamiento posterior a la compra.
* Integración con eventos externos.

---

# 3. Aplicación de Ejemplo

## Aplicación Seleccionada

Django SHOP

## Descripción

Django SHOP es un framework open source para la construcción de plataformas de comercio electrónico sobre Django.

La aplicación proporciona funcionalidades para administrar productos, clientes, carritos de compra, pagos, envíos y órdenes, permitiendo a los desarrolladores construir soluciones de e-commerce altamente personalizables.

## Funcionalidades Principales

### Gestión de Productos

* Catálogo de productos.
* Categorías.
* Variantes.
* Inventario.

### Gestión de Clientes

* Registro.
* Inicio de sesión.
* Direcciones.
* Perfil de usuario.

### Gestión de Carrito

* Adición de productos.
* Eliminación de productos.
* Actualización de cantidades.

### Procesamiento de Órdenes

* Creación de pedidos.
* Consulta de pedidos.
* Seguimiento de estados.

### Pagos

* Integración con pasarelas de pago.

### Envíos

* Gestión de métodos de envío.
* Cálculo de costos logísticos.

### Administración

* Gestión desde Django Admin.

## Repositorio Utilizado

Repositorio fork utilizado para el proyecto:

```text
https://github.com/sebastian-blip/django-shop-miso
```

Repositorio original:

```text
https://github.com/awesto/django-shop
```

## Tamaño de la Aplicación

Se realizó un análisis inicial del código fuente obteniendo aproximadamente:

```text
15.008 líneas de código Python
```

Por lo tanto, la aplicación cumple ampliamente con el requisito mínimo de 2.000 líneas de código establecido para el proyecto.

---

# 4. Propuesta Inicial de Modernización

## Componente Seleccionado

Se selecciona el módulo de gestión de órdenes como candidato para el experimento de modernización.

Componentes asociados:

```text
shop/views/order.py
shop/models/
shop/serializers/
shop/rest/
```

## Justificación

La gestión de órdenes representa uno de los procesos más críticos del negocio debido a que:

* Centraliza el proceso de compra.
* Interactúa con pagos y envíos.
* Posee límites funcionales bien definidos.
* Puede evolucionar de forma independiente.
* Permite aplicar estrategias de extracción progresiva.

## Arquitectura Objetivo

```mermeid
flowchart TD
    A["Django SHOP<br/>Monolito"]

    B["Order Service<br/>FastAPI"]
    C["Notification<br/>Service"]

    D["PostgreSQL"]

    A --> B
    A --> C

    B --> D
    C --> D
```

## Tecnología Objetivo

* FastAPI
* Docker
* PostgreSQL
* AWS Lambda
* Amazon SQS
* APIs REST

## Servicios Iniciales

### Crear Orden

```http
POST /orders
```

### Consultar Orden

```http
GET /orders/{id}
```

### Actualizar Orden

```http
PUT /orders/{id}
```

### Listar Órdenes

```http
GET /orders
```

---

# 5. Beneficios Esperados

* Reducción del acoplamiento.
* Mayor mantenibilidad.
* Escalabilidad independiente.
* Despliegues más simples.
* Integración más sencilla con servicios cloud.
* Evolución progresiva sin reescritura completa.
* Reducción de riesgos durante la modernización.

---

# 6. Riesgos de la Modernización

* Complejidad temporal durante la coexistencia entre monolito y microservicios.
* Incremento en la complejidad operacional.
* Necesidad de sincronización de datos.
* Mayor esfuerzo de pruebas e integración.

---

# 7. Uso de Inteligencia Artificial Generativa

Para el desarrollo de este trabajo se utilizaron herramientas de Inteligencia Artificial Generativa como apoyo en actividades de investigación, comprensión de conceptos, análisis arquitectónico y redacción técnica.

Las herramientas utilizadas fueron:

* ChatGPT
* NotebookLM

Estas herramientas fueron empleadas para:

* Comprender conceptos relacionados con modernización de software.
* Analizar la arquitectura de Django SHOP.
* Organizar la estructura del documento.
* Mejorar la redacción técnica.
* Generar versiones preliminares de diagramas y descripciones.

Todo el contenido generado fue revisado, validado y ajustado por los integrantes del equipo antes de ser incorporado al entregable final.
