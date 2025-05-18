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
com.example.model.PedidoModel.Pedido
:::
:::

::: {#class-description .section .class-description}

Enclosing class:
:   `PedidoModel`

------------------------------------------------------------------------

::: {.type-signature}
[public static class ]{.modifiers}[PedidoModel.Pedido]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Clase que representa un pedido realizado por un cliente.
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
    `Pedido(Date fecha,  float total,  PedidoModel.EstadoPedido estado,  int clienteId,  String vehiculoMatricula)`
    :::

    ::: {.col-last .even-row-color}
    ::: {.block}
    Constructor de un pedido.
    :::
    :::
    :::
    :::

-   ::: {#method-summary .section .method-summary}
    Method Summary
    --------------

    ::: {#method-summary-table}
    ::: {.table-tabs role="tablist" aria-orientation="horizontal"}
    All Methods
    Instance Methods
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

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `agregarDetalle(PedidoModel.DetallePedido d)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Agrega un detalle al pedido.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `int`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getClienteId()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `List<PedidoModel.DetallePedido>`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getDetalles()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `int`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getEmpleadoId()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `PedidoModel.EstadoPedido`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getEstado()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `Date`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getFecha()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `int`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getId()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `float`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getTotal()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `String`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getVehiculoMatricula()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `boolean`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `isNotificado()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setEmpleadoId(int empleadoId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setEstado(PedidoModel.EstadoPedido estado)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setId(int id)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setNotificado(boolean notificado)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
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

    -   ::: {#<init>(java.util.Date,float,com.example.model.PedidoModel.EstadoPedido,int,java.lang.String) .section .detail}
        ### Pedido

        ::: {.member-signature}
        [public]{.modifiers} [Pedido]{.element-name}[([Date](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Date.html "class or interface in java.util"){.external-link} fecha,
        float total,
        [PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model") estado,
        int clienteId,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} vehiculoMatricula)]{.parameters}
        :::

        ::: {.block}
        Constructor de un pedido.
        :::

        Parameters:
        :   `fecha` - Fecha del pedido.
        :   `total` - Total del pedido.
        :   `estado` - Estado actual del pedido.
        :   `clienteId` - ID del cliente.
        :   `vehiculoMatricula` - Matrícula del vehículo asociado.
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#agregarDetalle(com.example.model.PedidoModel.DetallePedido) .section .detail}
        ### agregarDetalle

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [agregarDetalle]{.element-name}[([PedidoModel.DetallePedido](PedidoModel.DetallePedido.html "class in com.example.model") d)]{.parameters}
        :::

        ::: {.block}
        Agrega un detalle al pedido.
        :::

        Parameters:
        :   `d` - Detalle del pedido.
        :::

    -   ::: {#getId() .section .detail}
        ### getId

        ::: {.member-signature}
        [public]{.modifiers} [int]{.return-type} [getId]{.element-name}()
        :::
        :::

    -   ::: {#setId(int) .section .detail}
        ### setId

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setId]{.element-name}[(int id)]{.parameters}
        :::
        :::

    -   ::: {#getFecha() .section .detail}
        ### getFecha

        ::: {.member-signature}
        [public]{.modifiers} [[Date](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Date.html "class or interface in java.util"){.external-link}]{.return-type} [getFecha]{.element-name}()
        :::
        :::

    -   ::: {#getTotal() .section .detail}
        ### getTotal

        ::: {.member-signature}
        [public]{.modifiers} [float]{.return-type} [getTotal]{.element-name}()
        :::
        :::

    -   ::: {#getEstado() .section .detail}
        ### getEstado

        ::: {.member-signature}
        [public]{.modifiers} [[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")]{.return-type} [getEstado]{.element-name}()
        :::
        :::

    -   ::: {#getClienteId() .section .detail}
        ### getClienteId

        ::: {.member-signature}
        [public]{.modifiers} [int]{.return-type} [getClienteId]{.element-name}()
        :::
        :::

    -   ::: {#getVehiculoMatricula() .section .detail}
        ### getVehiculoMatricula

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getVehiculoMatricula]{.element-name}()
        :::
        :::

    -   ::: {#isNotificado() .section .detail}
        ### isNotificado

        ::: {.member-signature}
        [public]{.modifiers} [boolean]{.return-type} [isNotificado]{.element-name}()
        :::
        :::

    -   ::: {#getDetalles() .section .detail}
        ### getDetalles

        ::: {.member-signature}
        [public]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[PedidoModel.DetallePedido](PedidoModel.DetallePedido.html "class in com.example.model")\>]{.return-type} [getDetalles]{.element-name}()
        :::
        :::

    -   ::: {#setNotificado(boolean) .section .detail}
        ### setNotificado

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setNotificado]{.element-name}[(boolean notificado)]{.parameters}
        :::
        :::

    -   ::: {#setEmpleadoId(int) .section .detail}
        ### setEmpleadoId

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setEmpleadoId]{.element-name}[(int empleadoId)]{.parameters}
        :::
        :::

    -   ::: {#getEmpleadoId() .section .detail}
        ### getEmpleadoId

        ::: {.member-signature}
        [public]{.modifiers} [int]{.return-type} [getEmpleadoId]{.element-name}()
        :::
        :::

    -   ::: {#setEstado(com.example.model.PedidoModel.EstadoPedido) .section .detail}
        ### setEstado

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setEstado]{.element-name}[([PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model") estado)]{.parameters}
        :::
        :::
    :::
:::
:::
:::
:::
