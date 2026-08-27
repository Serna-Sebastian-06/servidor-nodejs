# PhoneLux Store — API E-commerce de Celulares de Alta Gama

## Descripción

**PhoneLux Store** es el backend de una plataforma de comercio electrónico especializada en la venta de teléfonos celulares de gama alta (flagships de marcas como Apple, Samsung, Google, entre otras). El sistema expone una API RESTful encargada de gestionar catálogo de productos, usuarios, órdenes de compra, inventario y demás procesos propios de una tienda en línea, sirviendo como capa de datos y lógica de negocio para cualquier cliente (web, móvil o panel administrativo) que consuma sus endpoints.

Este proyecto se encuentra en su fase inicial de desarrollo, sentando las bases de arquitectura, conexión a base de datos y estructura de carpetas que soportarán el crecimiento de las funcionalidades del e-commerce.

## Software

- **Sistema operativo:** Multiplataforma (Windows, macOS, Linux)
- **Entorno de ejecución:** Node.js (versión LTS recomendada)
- **Gestor de paquetes:** npm
- **Motor de base de datos:** MySQL
- **Editor recomendado:** Visual Studio Code
- **Herramientas de prueba de API:** Postman / Insomnia (recomendado para probar los endpoints)

## Tecnologías utilizadas

| Tecnología   | Rol dentro del proyecto                                                        |
|--------------|---------------------------------------------------------------------------------|
| **Node.js**  | Entorno de ejecución de JavaScript en el servidor                              |
| **Express**  | Framework web para la creación de rutas, middlewares y controladores de la API |
| **Nodemon**  | Reinicio automático del servidor durante el desarrollo ante cambios en el código |
| **Sequelize**| ORM para el modelado y manejo de la base de datos relacional mediante JavaScript |
| **MySQL2**   | Driver de conexión entre Node.js/Sequelize y el motor de base de datos MySQL   |

## Propósito

El propósito de este proyecto es construir una solución robusta y escalable que permita:

- Centralizar la gestión del catálogo de celulares de alta gama (especificaciones, precios, stock, imágenes).
- Ofrecer una API confiable para procesos de compra, gestión de usuarios y control de pedidos.
- Establecer una arquitectura ordenada (rutas, controladores, modelos y middlewares) que facilite el mantenimiento y la incorporación de nuevas funcionalidades.
- Servir como base técnica para futuras integraciones (pasarelas de pago, autenticación, panel administrativo, notificaciones, etc.).

## Modelo de base de datos

El modelo relacional inicial contempla las siguientes entidades principales, gestionadas a través de Sequelize:

- **Usuario**: almacena la información de los clientes y administradores (nombre, correo, contraseña, rol).
- **Producto**: representa cada celular disponible en el catálogo (nombre, marca, modelo, descripción, precio, stock, imagen).
- **Categoría**: permite clasificar los productos (por marca, gama, sistema operativo, etc.).
- **Orden**: registra las compras realizadas por los usuarios (fecha, estado, total).
- **DetalleOrden**: relaciona los productos incluidos en cada orden con su cantidad y subtotal.
- **Carrito**: almacena temporalmente los productos seleccionados por un usuario antes de finalizar la compra.

### Relaciones principales

- Un **Usuario** puede tener muchas **Órdenes** (1:N).
- Una **Orden** puede tener muchos **DetalleOrden** (1:N).
- Un **Producto** puede pertenecer a una **Categoría**, y una **Categoría** puede tener muchos **Productos** (1:N).
- Un **Producto** puede aparecer en muchos **DetalleOrden**, y un **DetalleOrden** referencia a un solo **Producto** (N:1).

> El diagrama entidad-relación (DER) detallado se documentará y actualizará a medida que el modelo evolucione durante el desarrollo.

## Flujo de colaboración

Para mantener el orden en el desarrollo colaborativo del proyecto se seguirán las siguientes pautas:

1. **Clonar el repositorio** y crear una rama a partir de `develop` para cada nueva funcionalidad o corrección:
   ```bash
   git checkout -b feature/nombre-de-la-funcionalidad
   ```
2. **Instalar dependencias** antes de comenzar a trabajar:
   ```bash
   npm install
   ```
3. **Configurar variables de entorno** locales (archivo `.env`) con las credenciales de la base de datos, sin subirlas al repositorio.
4. **Desarrollar la funcionalidad** siguiendo la estructura de carpetas establecida (rutas, controladores, modelos, middlewares).
5. **Probar los cambios localmente** utilizando `nodemon` para verificar el correcto funcionamiento antes de subir el código.
6. **Realizar commits descriptivos**, siguiendo un formato claro (ejemplo: `feat: agregar modelo de producto`, `fix: corregir conexión a base de datos`).
7. **Abrir un Pull Request** hacia la rama `develop`, describiendo los cambios realizados.
8. **Revisión de código (Code Review)** por al menos un integrante del equipo antes de fusionar los cambios.
9. **Fusión (merge)** a `develop` una vez aprobado el Pull Request; la rama `main` se reserva para versiones estables listas para producción.

## Derechos de autor

© 2026 Sebastián Serna. Todos los derechos reservados.

Este proyecto y su código fuente son propiedad intelectual de Sebastián Serna, salvo que se indique lo contrario mediante los términos de licenciamiento descritos a continuación.

## Licenciamiento

Este proyecto se distribuye bajo los términos que el autor determine oportunamente (por ejemplo, MIT, Apache 2.0 o licencia propietaria). Mientras no se defina una licencia específica, queda prohibida la reproducción, distribución o modificación total o parcial del código sin autorización expresa y por escrito de Sebastián Serna.