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

    -   [Nested](#nested-class-summary)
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
-   [Nested](#nested-class-summary) \| 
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
com.example.model.PedidoModel
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[PedidoModel]{.element-name .type-name-label}
[extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Clase que gestiona la lógica de los pedidos, incluyendo la creación,
obtención y detalle de los pedidos.
:::
:::

::: {.section .summary}
-   ::: {#nested-class-summary .section .nested-class-summary}
    Nested Class Summary
    --------------------

    ::: {.caption}
    Nested Classes
    :::

    ::: {.summary-table .three-column-summary}
    ::: {.table-header .col-first}
    Modifier and Type
    :::

    ::: {.table-header .col-second}
    Class
    :::

    ::: {.table-header .col-last}
    Description
    :::

    ::: {.col-first .even-row-color}
    `static class `
    :::

    ::: {.col-second .even-row-color}
    `PedidoModel.DetallePedido`
    :::

    ::: {.col-last .even-row-color}
    ::: {.block}
    Clase que representa un detalle individual de un pedido (producto,
    cantidad, subtotal).
    :::
    :::

    ::: {.col-first .odd-row-color}
    `static enum `
    :::

    ::: {.col-second .odd-row-color}
    `PedidoModel.EstadoPedido`
    :::

    ::: {.col-last .odd-row-color}
    ::: {.block}
    Enumeración que representa los posibles estados de un pedido.
    :::
    :::

    ::: {.col-first .even-row-color}
    `static class `
    :::

    ::: {.col-second .even-row-color}
    `PedidoModel.Pedido`
    :::

    ::: {.col-last .even-row-color}
    ::: {.block}
    Clase que representa un pedido realizado por un cliente.
    :::
    :::
    :::
    :::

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
    `PedidoModel()`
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
    `static int`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `crearPedido(PedidoModel.Pedido pedido)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Crea un nuevo pedido y lo guarda en la base de datos.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static int`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerClienteIdPorUsuario(int usuarioId)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene el ID del cliente a partir de su ID de usuario.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<PedidoModel.DetallePedido>`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerDetallesPedido(int pedidoId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene los detalles de un pedido específico
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<String>`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerMatriculasVehiculos()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene una lista con las matrículas de todos los vehículos.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<PedidoModel.Pedido>`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerPedidosPorCliente(int clienteId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene todos los pedidos de un cliente específico
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<PedidoModel.Pedido>`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerPedidosPorClienteYEstado(int clienteId,  PedidoModel.EstadoPedido estado)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene los pedidos de un cliente filtrados por estado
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
        ### PedidoModel

        ::: {.member-signature}
        [public]{.modifiers} [PedidoModel]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#crearPedido(com.example.model.PedidoModel.Pedido) .section .detail}
        ### crearPedido

        ::: {.member-signature}
        [public
        static]{.modifiers} [int]{.return-type} [crearPedido]{.element-name}[([PedidoModel.Pedido](PedidoModel.Pedido.html "class in com.example.model") pedido)]{.parameters}
        :::

        ::: {.block}
        Crea un nuevo pedido y lo guarda en la base de datos. También
        guarda sus detalles y actualiza el stock de productos.
        :::

        Parameters:
        :   `pedido` - Pedido a crear.

        Returns:
        :   ID del nuevo pedido o -1 si falla.
        :::

    -   ::: {#obtenerClienteIdPorUsuario(int) .section .detail}
        ### obtenerClienteIdPorUsuario

        ::: {.member-signature}
        [public
        static]{.modifiers} [int]{.return-type} [obtenerClienteIdPorUsuario]{.element-name}[(int usuarioId)]{.parameters}
        :::

        ::: {.block}
        Obtiene el ID del cliente a partir de su ID de usuario.
        :::

        Parameters:
        :   `usuarioId` - ID del usuario.

        Returns:
        :   ID del cliente o -1 si no se encuentra.
        :::

    -   ::: {#obtenerMatriculasVehiculos() .section .detail}
        ### obtenerMatriculasVehiculos

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}\>]{.return-type} [obtenerMatriculasVehiculos]{.element-name}()
        :::

        ::: {.block}
        Obtiene una lista con las matrículas de todos los vehículos.
        :::

        Returns:
        :   Lista de matrículas.
        :::

    -   ::: {#obtenerPedidosPorCliente(int) .section .detail}
        ### obtenerPedidosPorCliente

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[PedidoModel.Pedido](PedidoModel.Pedido.html "class in com.example.model")\>]{.return-type} [obtenerPedidosPorCliente]{.element-name}[(int clienteId)]{.parameters}
        :::

        ::: {.block}
        Obtiene todos los pedidos de un cliente específico
        :::

        Parameters:
        :   `clienteId` - ID del cliente

        Returns:
        :   Lista de pedidos del cliente
        :::

    -   ::: {#obtenerPedidosPorClienteYEstado(int,com.example.model.PedidoModel.EstadoPedido) .section .detail}
        ### obtenerPedidosPorClienteYEstado

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[PedidoModel.Pedido](PedidoModel.Pedido.html "class in com.example.model")\>]{.return-type} [obtenerPedidosPorClienteYEstado]{.element-name}[(int clienteId,
        [PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model") estado)]{.parameters}
        :::

        ::: {.block}
        Obtiene los pedidos de un cliente filtrados por estado
        :::

        Parameters:
        :   `clienteId` - ID del cliente
        :   `estado` - Estado del pedido a filtrar

        Returns:
        :   Lista de pedidos filtrados
        :::

    -   ::: {#obtenerDetallesPedido(int) .section .detail}
        ### obtenerDetallesPedido

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[PedidoModel.DetallePedido](PedidoModel.DetallePedido.html "class in com.example.model")\>]{.return-type} [obtenerDetallesPedido]{.element-name}[(int pedidoId)]{.parameters}
        :::

        ::: {.block}
        Obtiene los detalles de un pedido específico
        :::

        Parameters:
        :   `pedidoId` - ID del pedido

        Returns:
        :   Lista de detalles del pedido
        :::
    :::
:::
:::
:::
:::
