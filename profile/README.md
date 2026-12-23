# 🏡 Home Rent Solution · Backend

![Java](https://img.shields.io/badge/Java-25-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-microservicios-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-una_BD_por_servicio-4479A1?logo=mysql&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-eventos-FF6600?logo=rabbitmq&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-374_pruebas-2088FF?logo=githubactions&logoColor=white)

Backend de una plataforma chilena de arriendo de propiedades por temporada. Son **11 microservicios en Spring Boot**, cada uno con su **propia base de datos MySQL**. Se comunican por REST (OpenFeign) y por **eventos en RabbitMQ**, detrás de un **API Gateway con autenticación JWT**.

Cada repo compila y corre sus pruebas con **GitHub Actions** en cada push: **374 pruebas** en total, con JUnit 5, Mockito y H2 en memoria.

🔗 **Frontend:** [homerentsolution-web](https://github.com/HomeRentSolutionII/homerentsolution-web) · 🚀 **Cómo levantarlo:** [Infraestructura](https://github.com/Home-Rent-Solution/Infraestructura)

## Arquitectura

```mermaid
flowchart LR
    FE["Frontend<br/>React"] -->|"REST + JWT"| GW["API Gateway :8090<br/>valida token y rol"]
    GW -.-|"descubrimiento"| EU["Eureka :8761"]
    GW --> US["MS-Usuarios"]
    GW --> PR["MS-Propiedades"]
    GW --> RE["MS-Reservas"]
    GW --> OT["8 servicios más"]
    RE <-->|"eventos"| MQ{{"RabbitMQ"}}
    MQ <--> PA["MS-Pagos"]
    MQ <--> LI["MS-Limpieza"]
```

Cada servicio es dueño de sus datos: ninguno lee la base de otro. Cuando necesita información de otro servicio, la pide por su API o la recibe como evento.

## Microservicios

| Servicio | Puerto | Base de datos | Responsabilidad |
|---|---|---|---|
| [MS-Usuarios](https://github.com/Home-Rent-Solution/MS-Usuarios) | 8091 | `db_usuarios` | Cuentas, login y registro; emite los tokens JWT de acceso y de renovación |
| [MS-Propiedades](https://github.com/Home-Rent-Solution/MS-Propiedades) | 8081 | `db_propiedades` | Catálogo de propiedades; antes de publicar, valida con MS-Anfitriones que el anfitrión esté verificado |
| [MS-Anfitriones](https://github.com/Home-Rent-Solution/MS-Anfitriones) | 8082 | `db_anfitriones` | Perfil y verificación de anfitriones; el administrador los verifica desde el panel |
| [MS-Inquilinos](https://github.com/Home-Rent-Solution/MS-Inquilinos) | 8083 | `db_inquilinos` | Perfil de inquilinos; un inquilino bloqueado no puede reservar ni comentar |
| [MS-Reservas](https://github.com/Home-Rent-Solution/MS-Reservas) | 8084 | `db_reservas` | Reservas: calcula el total, rechaza a inquilinos bloqueados y publica `reserva.creada` y `reserva.cancelada` en RabbitMQ (con respaldo por Feign) |
| [MS-Pagos](https://github.com/Home-Rent-Solution/MS-Pagos) | 8085 | `db_pagos` | Pagos con Webpay Plus (ambiente de integración de Transbank): cobra la estadía más el seguro, confirma la reserva sola y guarda el reembolso al cancelar |
| [MS-Limpieza](https://github.com/Home-Rent-Solution/MS-Limpieza) | 8086 | `db_limpieza` | Agenda la limpieza de cada reserva para su día de salida al recibir `reserva.creada`; el administrador la avanza desde el panel |
| [MS-Mensajeria](https://github.com/Home-Rent-Solution/MS-Mensajeria) | 8087 | `db_mensajeria` | Avisos al inquilino (reserva confirmada, en Mis mensajes) y formulario de contacto |
| [MS-Precios](https://github.com/Home-Rent-Solution/MS-Precios) | 8088 | `db_precios` | Precio por temporada (multiplicador sobre el precio base) |
| [MS-Seguros](https://github.com/Home-Rent-Solution/MS-Seguros) | 8089 | `db_seguros` | Seguros de estadía: planes Básico y Premium, precio según las noches; se contratan antes de pagar y MS-Pagos los suma al cobro |
| [MS-Comentarios](https://github.com/Home-Rent-Solution/MS-Comentarios) | 8080 | `db_comentarios` | Reseñas y puntuaciones; solo publica quien arrendó la propiedad (consulta a MS-Reservas) |
| [API-Gateway](https://github.com/Home-Rent-Solution/API-Gateway) | 8090 | — | Punto de entrada único: enruta, valida el JWT y los permisos por rol, y reúne Swagger |
| [Eureka](https://github.com/Home-Rent-Solution/Eureka) | 8761 | — | Registro y descubrimiento de servicios |

## Eventos (RabbitMQ)

| Publica | Evento | Lo reciben |
|---|---|---|
| MS-Reservas (`reservas.exchange`) | `reserva.creada`, `reserva.cancelada` | MS-Pagos y MS-Limpieza, cada uno en su propia cola |
| MS-Pagos (`pagos.exchange`) | `pago.creado`, `pago.eliminado` | MS-Reservas |
| MS-Limpieza (`limpiezas.exchange`) | `limpieza.estado.cambiado` | — |

## Stack

Java 25 · Spring Boot · Spring Cloud Gateway · Eureka · OpenFeign · Spring Data JPA · MySQL · RabbitMQ · JWT · Swagger (springdoc) · JUnit, Mockito y H2 · JaCoCo · GitHub Actions

## Equipo

| Integrante | Servicios |
|---|---|
| [Víctor Urra](https://github.com/victorurravalenzuela) | MS-Usuarios (JWT), MS-Propiedades, MS-Inquilinos, MS-Anfitriones, MS-Comentarios, seguridad del API Gateway e Infraestructura |
| Noemí Paillallao | MS-Reservas, MS-Pagos y MS-Limpieza |
| Catalina Barrios | MS-Mensajeria, MS-Precios y MS-Seguros |

Proyecto de **DSY1103 Desarrollo Full Stack I** (Duoc UC, 2026).
