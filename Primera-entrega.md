
# Identificación de un Escenario de Modernización de Software

## Integrantes

* HECTOR VINICIO LOPEZ MOLINARES
* MIGUEL ANGEL MORENO PAEZ
* SEBASTIAN BETANCOURTH ZAPATA

---

# 1. Motivación

Las plataformas de comercio electrónico deben evolucionar constantemente para responder a nuevos requerimientos de negocio, integraciones con servicios externos y demandas de escalabilidad. A medida que estos sistemas crecen, las arquitecturas monolíticas pueden dificultar la incorporación de cambios, aumentar el acoplamiento entre componentes y elevar los costos de mantenimiento.

Para este proyecto se seleccionó **Django SHOP**, un framework de comercio electrónico desarrollado sobre Django que proporciona funcionalidades para la gestión de productos, clientes, carritos de compra, pagos y órdenes.

Aunque Django SHOP ofrece una arquitectura modular y extensible, muchas implementaciones se despliegan como una única aplicación. Esto dificulta la evolución independiente de algunos componentes críticos y limita la adopción de arquitecturas más flexibles orientadas a servicios.

La modernización propuesta busca mejorar la arquitectura de la aplicación mediante la desacoplación progresiva de componentes de negocio, manteniendo la funcionalidad existente y reduciendo el riesgo asociado a una reescritura completa.

## Tecnología Origen

* Python
* Django
* Django ORM
* Django REST Framework
* Arquitectura monolítica modular
* PostgreSQL/MySQL

## Estrategia de Modernización

La estrategia seleccionada corresponde a **Revamp**, ya que se busca modernizar la arquitectura y mejorar la mantenibilidad del sistema sin reemplazar completamente la lógica de negocio existente.

La propuesta consiste en evolucionar progresivamente algunos componentes del sistema hacia servicios independientes que puedan escalar y evolucionar de manera autónoma.

---

# 2. Entendimiento del Legado

## 2.1 Tecnología Legada

La aplicación seleccionada está construida sobre Django SHOP, un framework open source para el desarrollo de plataformas de comercio electrónico basado en Django.

Según su documentación oficial, Django SHOP fue diseñado siguiendo principios de extensibilidad, separación de responsabilidades y reutilización de componentes, permitiendo que cada implementación agregue funcionalidades específicas mediante extensiones y plugins.

### Características Principales

* Framework desarrollado en Python.
* Basado en Django.
* Arquitectura modular.
* Patrón MVT (Model – View – Template).
* Persistencia mediante ORM.
* Exposición de servicios REST.
* Sistema extensible mediante plugins.
* Gestión de productos y catálogo.
* Gestión de carritos de compra.
* Gestión de órdenes.
* Integración con pagos.
* Integración con métodos de envío.

### Principios Arquitectónicos

#### Single Source of Truth

La información se define una única vez y es reutilizada por diferentes componentes del sistema.

#### Separation of Concerns

Las responsabilidades se encuentran distribuidas en módulos especializados.

#### Inversion of Control

Las decisiones de negocio específicas son delegadas a implementaciones particulares.

#### Feature Completeness

Las nuevas funcionalidades se agregan mediante extensiones sin modificar el núcleo del framework.

#### Minimalism

El framework proporciona únicamente los componentes fundamentales necesarios para construir una solución de comercio electrónico.

---

# 2.2 Arquitectura de la Tecnología Legada

Django SHOP implementa una arquitectura modular construida sobre Django.

## Arquitectura General

```mermaid
flowchart TD

    Client["Cliente Web"]

    URL["URL Dispatcher"]

    subgraph Presentation["Presentation Layer"]
        Views["Views
        Catalog | Cart | Checkout | Orders | Auth"]
    end

    subgraph Business["Business Layer"]
        Services["Products | Orders | Payments
        Shipping | Modifiers | Search | Cascade"]
    end

    subgraph Data["Data Layer"]
        Models["Models"]
        ORM["Database ORM"]
    end

    DB[("Base de Datos")]

    Client --> URL
    URL --> Views
    Views --> Services
    Services --> Models
    Models --> ORM
    ORM --> DB
```

### Componentes Identificados

#### Models

Gestionan la persistencia de datos mediante el ORM de Django.

```text
shop/models/
```

#### Views

Implementan la lógica de presentación y exponen funcionalidades al usuario.

```text
shop/views/
```

#### URLs

Gestionan el enrutamiento de solicitudes HTTP.

```text
shop/urls/
```

#### REST API

Permite exponer funcionalidades mediante servicios REST.

```text
shop/rest/
```

#### Payment

Gestiona mecanismos de pago.

```text
shop/payment/
```

#### Shipping

Gestiona métodos de envío.

```text
shop/shipping/
```

#### Search

Implementa funcionalidades de búsqueda.

```text
shop/search/
```

#### Modifiers

Permiten modificar dinámicamente el cálculo de impuestos, descuentos y costos asociados al carrito.

```text
shop/modifiers/
```

---

# 3. Aplicación de Ejemplo

## Aplicación Seleccionada

Django SHOP

## Descripción

Django SHOP es un framework open source para la construcción de plataformas de comercio electrónico sobre Django.

Proporciona funcionalidades para administrar productos, clientes, carritos de compra, pagos, envíos y órdenes, permitiendo construir soluciones de comercio electrónico altamente personalizables.

## Funcionalidades Principales

### Gestión de Productos

* Catálogo de productos.
* Categorías.
* Variantes.
* Inventario.

### Gestión de Clientes

* Registro.
* Inicio de sesión.
* Administración de perfiles.
* Gestión de direcciones.

### Gestión de Carrito

* Adición de productos.
* Eliminación de productos.
* Actualización de cantidades.

### Gestión de Órdenes

* Creación de pedidos.
* Consulta de pedidos.
* Seguimiento de estados.

### Pagos

* Integración con pasarelas de pago.

### Envíos

* Gestión de métodos de envío.
* Cálculo de costos logísticos.

### Administración

* Gestión mediante Django Admin.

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

Se realizó un análisis del código fuente obteniendo aproximadamente:

```text
15008 líneas de código Python
```

La aplicación supera ampliamente el requisito mínimo de 2000 líneas de código establecido para el proyecto.

---

# 4. Propuesta Inicial de Modernización

## Componente Seleccionado

Se propone modernizar inicialmente el módulo de gestión de órdenes.

### Justificación

La gestión de órdenes representa uno de los procesos más importantes del negocio debido a que:

* Centraliza el proceso de compra.
* Interactúa con pagos y envíos.
* Posee límites funcionales claramente definidos.
* Puede evolucionar de forma independiente.
* Permite validar la viabilidad de una arquitectura más desacoplada.

## Arquitectura Objetivo

```mermaid
flowchart TD
    A["Django SHOP
Monolito"]

    B["Order Service
FastAPI"]

    C["Notification
Service"]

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

* Mayor mantenibilidad.
* Menor acoplamiento entre componentes.
* Evolución independiente de módulos.
* Mejor escalabilidad.
* Facilidad de integración con nuevos servicios.
* Preparación para arquitecturas orientadas a servicios.
* Reducción del riesgo frente a una migración completa.

---

# 6. Riesgos de la Modernización

* Complejidad durante la coexistencia entre componentes modernizados y componentes legados.
* Necesidad de mantener compatibilidad entre servicios.
* Mayor complejidad operativa inicial.
* Incremento en las actividades de pruebas e integración.

---

# 7. Uso de Inteligencia Artificial Generativa

Para el desarrollo de este trabajo se utilizaron herramientas de Inteligencia Artificial Generativa como apoyo para investigación, análisis arquitectónico y redacción técnica.

Las herramientas utilizadas fueron:

* ChatGPT
* NotebookLM

Estas herramientas se emplearon para:

* Comprender conceptos relacionados con modernización de software.
* Analizar la arquitectura de Django SHOP.
* Organizar la estructura del documento.
* Mejorar la redacción técnica.
* Generar diagramas preliminares.

Todo el contenido fue revisado, validado y ajustado por los integrantes del equipo antes de su incorporación al entregable final.
