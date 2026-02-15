# Análisis y Estrategia de Migración para Deluxe Cars

Este documento detalla la abstracción del funcionamiento actual del sistema "Deluxe Cars" (WPF Desktop) y propone una estrategia para migrar su lógica de negocio y base de datos a una aplicación web moderna.

## 1. Abstracción del Sistema Actual

El sistema es una aplicación de escritorio monolítica basada en **WPF** y el patrón **MVVM** (Model-View-ViewModel), utilizando **Entity Framework Core** para el acceso a datos en **SQL Server**.

### 1.1 Modelo de Datos (Base de Datos)

La base de datos está normalizada y estructurada alrededor de tres ejes principales:

1.  **Catálogos y Maestros**:
    *   `Producto`: Información base del producto (Nombre, Precio, Categoría). **Nota importante**: No almacena el stock actual como un valor estático editable, sino que se calcula.
    *   `Cliente` y `Proveedor`: Entidades de negocio con información de contacto y ubicación (`Municipio`, `Departamento`).
    *   `Usuario`: Sistema de autenticación propio con `Rol` (Admin/Empleado) y seguridad (Hash/Salt personalizado).
    *   `Configuracion`: Singleton que almacena datos de la empresa e impuestos (IVA).

2.  **Gestión de Inventario (Core)**:
    *   **Modelo Transaccional**: El inventario no es un campo estático. Se basa en la tabla `MovimientoInventario`.
    *   **Cálculo de Stock**: `Stock Actual = Suma(Movimientos de Entrada) - Suma(Movimientos de Salida)`.
    *   `StockMinimo` y `StockMaximo`: Propiedades en `Producto` para lógica de alertas, no para limitar transacciones duras a nivel de BD.

3.  **Transacciones Comerciales**:
    *   `Factura`: Cabecera de venta. Relacionada con `Cliente`, `Usuario` y `MetodoPago`.
    *   `DetalleFactura`: Líneas de la factura. Vincula `Producto` o `Servicio` con Precio y Cantidad.
    *   `Pedido` (Compras): Gestión de adquisiciones a proveedores.
    *   `PagoCliente` y `PagoProveedor`: Registro de flujos de caja asociados a facturas o pedidos.

### 1.2 Lógica de Negocio Crítica

Actualmente, la lógica de negocio reside principalmente en dos lugares: **ViewModels** (Capa de Presentación) y **Repositorios** (Capa de Datos).

*   **Inventario Dinámico**:
    *   La lógica para calcular el stock reside en `ProductoRepository`.
    *   Al realizar una venta (`FacturacionViewModel`), se insertan registros en `MovimientoInventario` con cantidades negativas.
    *   Al recibir un pedido (`RecepcionPedidoViewModel`), se insertan registros positivos.

*   **Facturación y Caja**:
    *   Los cálculos de `SubTotal`, `IVA` y `Total` se realizan en tiempo real en la entidad `Factura` (propiedades no mapeadas) y en el ViewModel.
    *   El estado de pago (`Pendiente`, `Pagada`) se deriva del saldo pendiente (`Total - Pagos`).

*   **Seguridad**:
    *   Implementación personalizada de hashing (SHA256 con Salt) en `Usuario`.
    *   Roles definidos en base de datos (`Administrador`, `Empleado`).

---

## 2. Estrategia de Migración a Web

Para migrar a una arquitectura web escalable, se recomienda separar el **Backend** (Lógica y Datos) del **Frontend** (Interfaz de Usuario).

### 2.1 Arquitectura Propuesta

*   **Backend**: ASP.NET Core Web API (.NET 8).
*   **Frontend**: SPA (React, Angular, Vue) o Blazor WebAssembly.
*   **Base de Datos**: SQL Server (reutilizando el esquema existente).

### 2.2 Pasos de Migración

#### Paso 1: Capa de Acceso a Datos (Infrastructure)
1.  **Extraer Entidades**: Mover el proyecto `DeluxeCarsEntities` a una biblioteca de clases .NET Standard o .NET 8 para que sea compartida entre la App de Escritorio (si se mantiene) y la nueva Web API.
2.  **Migrar Contexto**: Llevar `AppDbContext` a esta nueva biblioteca. Asegurar que las configuraciones `OnModelCreating` se mantengan intactas.
3.  **Adaptar Repositorios**: Convertir los `Repositories` actuales (`ProductoRepository`, etc.) en servicios inyectables o mantener el patrón repositorio, pero eliminando cualquier dependencia de WPF (como `ObservableCollection` si la hubiera).

#### Paso 2: Capa de Servicios (Business Logic)
Esta es la parte más crítica. Debes extraer la lógica que hoy vive en los `ViewModels` y encapsularla en **Servicios de Dominio**.

*   **`FacturacionService`**:
    *   Recibir DTOs (Data Transfer Objects) de venta.
    *   Validar stock (usando `ProductoRepository`).
    *   Crear la transacción (Factura + Detalles).
    *   Generar automáticamente los `MovimientoInventario` de salida.
    *   Manejar la transacción de base de datos (`UnitOfWork`).

*   **`InventarioService`**:
    *   Exponer métodos para consultar stock (`GetStock(id)`).
    *   Gestionar entradas de mercancía (Pedidos).
    *   Alertas de stock bajo.

*   **`AuthService`**:
    *   Migrar la lógica de login de `LoginViewModel`.
    *   Generar **JWT Tokens** para la autenticación en la API en lugar de mantener estado en memoria.

#### Paso 3: API y Controladores
Crear controladores API (`ProductsController`, `SalesController`) que inyecten y utilicen estos nuevos Servicios.

*   *Ejemplo*: `POST /api/sales` -> Llama a `FacturacionService.CrearFactura()`.

#### Paso 4: Frontend Web
Desarrollar la interfaz web consumiendo la API.

*   Las validaciones visuales (como campos requeridos) se hacen en el cliente.
*   Las validaciones de negocio (stock suficiente, precios correctos) las hace la API y devuelve errores estructurados (400 Bad Request).

### 2.3 Tecnologías Recomendadas

*   **Backend**: .NET 8 (C#).
*   **ORM**: Entity Framework Core 8+.
*   **Auth**: ASP.NET Core Identity (recomendado migrar a este estándar) o JWT con la tabla `Usuario` actual.
*   **Hosting**: Azure App Service, IIS o Docker Containers.

### 2.4 Consideraciones Especiales

*   **Concurrencia**: En web, múltiples usuarios pueden vender el mismo producto a la vez. Implementar manejo de concurrencia optimista en el `FacturacionService` para evitar vender sin stock.
*   **Estado**: La web es "stateless". No uses variables globales estáticas. Todo el estado debe viajar en la solicitud o estar en la base de datos/caché (Redis).
