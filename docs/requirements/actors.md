# Actores, Requerimientos de Usuario, Funcionales y No Funcionales

## Actores del Sistema

- **Administrador:** Gestiona usuarios, registra prendas en el inventario y supervisa las ventas.
- **Vendedor:** Inicia sesión, consulta stock y registra ventas en caja.
- **Cliente:** Realiza compras en la tienda y recibe su comprobante de venta.

## Los 3 Requerimientos de Usuario Seleccionados

- **RU-01 (Acceso al sistema):** Como Administrador o Vendedor, necesito iniciar sesión con usuario y contraseña según mi rol para proteger la información de la tienda.
- **RU-02 (Control de prendas):** Como Administrador, necesito registrar prendas con código, precio y stock inicial para controlar las existencias disponibles.
- **RU-03 (Registro de ventas):** Como Vendedor, necesito registrar ventas calculando el total y descontando el stock automáticamente para agilizar la atención.

## Requerimientos Funcionales (RF)

- **RF-01 (RU-01):** Validar usuario y contraseña al iniciar sesión diferenciando roles.
- **RF-02 (RU-01):** Bloquear la cuenta al acumular 3 intentos fallidos consecutivos.
- **RF-03 (RU-02):** Registrar prendas con código único, precio positivo y stock inicial.
- **RF-04 (RU-02):** Consultar el stock disponible de una prenda por su código.
- **RF-05 (RU-03):** Calcular el total de la venta según el precio unitario y la cantidad vendida.
- **RF-06 (RU-03):** Validar disponibilidad y descontar automáticamente el stock al confirmar la venta.

## Requerimientos No Funcionales (RNF)

- **RNF-01 (Seguridad):** Bloquear accesos no autorizados y proteger las credenciales de usuario.
- **RNF-02 (Usabilidad):** Interfaz simple para completar una venta en menos de 1 minuto.
- **RNF-03 (Fiabilidad):** Evitar stock negativo rechazando ventas que superen las existencias.
- **RNF-04 (Rendimiento):** Responder consultas de stock y ventas en menos de 2 segundos.
