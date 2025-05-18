<div>

JavaScript is disabled on your browser.

</div>

::: {.flex-box}
::: {#navbar-top .top-nav}
[ ]{.nav-bar-toggle-icon}[ ]{.nav-bar-toggle-icon}[ ]{.nav-bar-toggle-icon}

::: {.skip-nav}
[Skip navigation links](#skip-navbar-top "Skip navigation links")
:::

-   [Module](../../../module-summary.html)
-   [Package](package-summary.html)
-   Class
-   [Tree](package-tree.html)
-   [Index](../../../../index-files/index-1.html)
-   [Help](../../../../help-doc.html#class)

```{=html}
<!-- -->
```
-   Summary:

    -   Nested
    -   Field
    -   [Constr](#constructor-summary)
    -   [Method](#method-summary)

-   Detail:

    -   Field
    -   [Constr](#constructor-detail)
    -   [Method](#method-detail)
:::

::: {.sub-nav}
::: {#navbar-sub-list}
-   Summary: 
-   Nested \| 
-   Field \| 
-   [Constr](#constructor-summary) \| 
-   [Method](#method-summary)

```{=html}
<!-- -->
```
-   Detail: 
-   Field \| 
-   [Constr](#constructor-detail) \| 
-   [Method](#method-detail)
:::

::: {.nav-list-search}
[SEARCH](../../../../search.html)
:::
:::

[]{#skip-navbar-top .skip-nav}

::: {.flex-content}
::: {role="main"}
::: {.header}
::: {.sub-title}
[Module]{.module-label-in-type} [com.example.cannagrow](../../../module-summary.html)
:::

::: {.sub-title}
[Package]{.package-label-in-type} [com.example.model](package-summary.html)
:::
:::

::: {.inheritance title="Inheritance Tree"}
[java.lang.Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}

::: {.inheritance}
com.example.model.PedidoAdminModel
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[PedidoAdminModel]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::
:::

::: {.section .summary}
-   ::: {#constructor-summary .section .constructor-summary}
    Constructor Summary
    -------------------

    ::: {.caption}
    Constructors
    :::

    ::: {.summary-table .two-column-summary}
    ::: {.table-header .col-first}
    Constructor
    :::

    ::: {.table-header .col-last}
    Description
    :::

    ::: {.col-constructor-name .even-row-color}
    `PedidoAdminModel()`
    :::

    ::: {.col-last .even-row-color}
     
    :::
    :::
    :::

-   ::: {#method-summary .section .method-summary}
    Method Summary
    --------------

    ::: {#method-summary-table}
    ::: {.table-tabs role="tablist" aria-orientation="horizontal"}
    All Methods
    Static Methods
    Concrete Methods
    :::

    ::: {#method-summary-table.tabpanel role="tabpanel" aria-labelledby="method-summary-table-tab0"}
    ::: {.summary-table .three-column-summary}
    ::: {.table-header .col-first}
    Modifier and Type
    :::

    ::: {.table-header .col-second}
    Method
    :::

    ::: {.table-header .col-last}
    Description
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static boolean`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `actualizarEstadoPedido(int pedidoId,  PedidoModel.EstadoPedido nuevoEstado)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Actualiza el estado de un pedido específico.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static boolean`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `asignarEmpleadoAPedido(int pedidoId,  int empleadoId)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Asigna un empleado a un pedido determinado.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `devolverStockPedidoCancelado(int pedidoId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Devuelve el stock de los productos de un pedido cancelado.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<UsuarioModel>`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerEmpleadosDisponibles()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene una lista de empleados disponibles, incluyendo aquellos con
    rol \"Empleado\" o \"Repartidor\".
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static String`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerNombreClientePorId(int clienteId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene el nombre del cliente a partir de su ID.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<PedidoModel.Pedido>`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerPedidosPorEmpleado(int empleadoId)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene todos los pedidos asignados a un empleado específico.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<PedidoModel.Pedido>`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerPedidosPorEstado(PedidoModel.EstadoPedido estado,  int pagina,  int limite)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene una lista de pedidos filtrados por estado, de forma
    paginada.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<PedidoModel.Pedido>`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerTodosPedidos(int offset,  int limit)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene todos los pedidos paginados según el offset y el límite
    especificados.
    :::
    :::
    :::
    :::
    :::

    ::: {.inherited-list}
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link} {#methods-inherited-from-class-java.lang.Object}

    `clone, equals, finalize, getClass, hashCode, notify, notifyAll, toString, wait, wait, wait`
    :::
    :::
:::

::: {.section .details}
-   ::: {#constructor-detail .section .constructor-details}
    Constructor Details
    -------------------

    -   ::: {#<init>() .section .detail}
        ### PedidoAdminModel

        ::: {.member-signature}
        [public]{.modifiers} [PedidoAdminModel]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#obtenerTodosPedidos(int,int) .section .detail}
        ### obtenerTodosPedidos

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[PedidoModel.Pedido](PedidoModel.Pedido.html "class in com.example.model")\>]{.return-type} [obtenerTodosPedidos]{.element-name}[(int offset,
        int limit)]{.parameters}
        :::

        ::: {.block}
        Obtiene todos los pedidos paginados según el offset y el límite
        especificados.
        :::

        Parameters:
        :   `offset` - Desplazamiento desde donde empezar a obtener los
            pedidos.
        :   `limit` - Número máximo de pedidos a obtener.

        Returns:
        :   Lista de objetos
            [`PedidoModel.Pedido`](PedidoModel.Pedido.html "class in com.example.model").
        :::

    -   ::: {#obtenerPedidosPorEstado(com.example.model.PedidoModel.EstadoPedido,int,int) .section .detail}
        ### obtenerPedidosPorEstado

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[PedidoModel.Pedido](PedidoModel.Pedido.html "class in com.example.model")\>]{.return-type} [obtenerPedidosPorEstado]{.element-name}[([PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model") estado,
        int pagina, int limite)]{.parameters}
        :::

        ::: {.block}
        Obtiene una lista de pedidos filtrados por estado, de forma
        paginada.
        :::

        Parameters:
        :   `estado` - Estado del pedido a filtrar.
        :   `pagina` - Número de página actual.
        :   `limite` - Número de pedidos por página.

        Returns:
        :   Lista de pedidos con el estado especificado.
        :::

    -   ::: {#actualizarEstadoPedido(int,com.example.model.PedidoModel.EstadoPedido) .section .detail}
        ### actualizarEstadoPedido

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [actualizarEstadoPedido]{.element-name}[(int pedidoId,
        [PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model") nuevoEstado)]{.parameters}
        :::

        ::: {.block}
        Actualiza el estado de un pedido específico.
        :::

        Parameters:
        :   `pedidoId` - ID del pedido a actualizar.
        :   `nuevoEstado` - Nuevo estado que se asignará al pedido.

        Returns:
        :   `true` si la actualización fue exitosa, `false` en caso
            contrario.
        :::

    -   ::: {#devolverStockPedidoCancelado(int) .section .detail}
        ### devolverStockPedidoCancelado

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [devolverStockPedidoCancelado]{.element-name}[(int pedidoId)]{.parameters}
        :::

        ::: {.block}
        Devuelve el stock de los productos de un pedido cancelado.
        :::

        Parameters:
        :   `pedidoId` - ID del pedido cancelado.
        :::

    -   ::: {#obtenerNombreClientePorId(int) .section .detail}
        ### obtenerNombreClientePorId

        ::: {.member-signature}
        [public
        static]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [obtenerNombreClientePorId]{.element-name}[(int clienteId)]{.parameters}
        :::

        ::: {.block}
        Obtiene el nombre del cliente a partir de su ID.
        :::

        Parameters:
        :   `clienteId` - ID del cliente.

        Returns:
        :   Nombre del cliente si se encuentra, o \"Cliente
            desconocido\" en caso contrario.
        :::

    -   ::: {#obtenerEmpleadosDisponibles() .section .detail}
        ### obtenerEmpleadosDisponibles

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[UsuarioModel](UsuarioModel.html "class in com.example.model")\>]{.return-type} [obtenerEmpleadosDisponibles]{.element-name}()
        :::

        ::: {.block}
        Obtiene una lista de empleados disponibles, incluyendo aquellos
        con rol \"Empleado\" o \"Repartidor\".
        :::

        Returns:
        :   Lista de objetos
            [`UsuarioModel`](UsuarioModel.html "class in com.example.model")
            representando empleados disponibles.
        :::

    -   ::: {#asignarEmpleadoAPedido(int,int) .section .detail}
        ### asignarEmpleadoAPedido

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [asignarEmpleadoAPedido]{.element-name}[(int pedidoId,
        int empleadoId)]{.parameters}
        :::

        ::: {.block}
        Asigna un empleado a un pedido determinado.
        :::

        Parameters:
        :   `pedidoId` - ID del pedido.
        :   `empleadoId` - ID del empleado que se asignará.

        Returns:
        :   `true` si se asignó correctamente, `false` si ocurrió un
            error.
        :::

    -   ::: {#obtenerPedidosPorEmpleado(int) .section .detail}
        ### obtenerPedidosPorEmpleado

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[PedidoModel.Pedido](PedidoModel.Pedido.html "class in com.example.model")\>]{.return-type} [obtenerPedidosPorEmpleado]{.element-name}[(int empleadoId)]{.parameters}
        :::

        ::: {.block}
        Obtiene todos los pedidos asignados a un empleado específico.
        :::

        Parameters:
        :   `empleadoId` - ID del empleado.

        Returns:
        :   Lista de objetos
            [`PedidoModel.Pedido`](PedidoModel.Pedido.html "class in com.example.model")
            asignados al empleado.
        :::
    :::
:::
:::
:::
:::
