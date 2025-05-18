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
com.example.model.CarritoModel
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[CarritoModel]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Modelo para gestionar el carrito de la compra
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
    `CarritoModel.ItemCarrito`
    :::

    ::: {.col-last .even-row-color}
    ::: {.block}
    Clase interna para representar un item del carrito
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
    `CarritoModel()`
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
    `actualizarCantidad(Producto producto,  int cantidad)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Actualiza la cantidad de un producto en el carrito
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static boolean`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `agregarProducto(Producto producto,  int cantidad)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Agrega un producto al carrito
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static boolean`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `crearPedidoDesdeCarrito(int clienteId,  String vehiculoMatricula)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene todos los items del carrito
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `eliminarProducto(Producto producto)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Elimina un producto del carrito
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static boolean`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `estaVacio()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Comprueba si el carrito está vacío
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static int`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `getCantidadTotal()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene la cantidad total de productos en el carrito
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<CarritoModel.ItemCarrito>`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `getItems()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene todos los items del carrito
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static int`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `getNumeroItems()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene el número de productos diferentes en el carrito
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static float`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `getTotal()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene el total del carrito
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `vaciarCarrito()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Vacía el carrito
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
        ### CarritoModel

        ::: {.member-signature}
        [public]{.modifiers} [CarritoModel]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#agregarProducto(com.example.model.Producto,int) .section .detail}
        ### agregarProducto

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [agregarProducto]{.element-name}[([Producto](Producto.html "class in com.example.model") producto,
        int cantidad)]{.parameters}
        :::

        ::: {.block}
        Agrega un producto al carrito
        :::

        Parameters:
        :   `producto` - El producto a agregar
        :   `cantidad` - La cantidad a agregar

        Returns:
        :   true si se agregó correctamente, false si no hay suficiente
            stock
        :::

    -   ::: {#eliminarProducto(com.example.model.Producto) .section .detail}
        ### eliminarProducto

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [eliminarProducto]{.element-name}[([Producto](Producto.html "class in com.example.model") producto)]{.parameters}
        :::

        ::: {.block}
        Elimina un producto del carrito
        :::

        Parameters:
        :   `producto` - El producto a eliminar
        :::

    -   ::: {#actualizarCantidad(com.example.model.Producto,int) .section .detail}
        ### actualizarCantidad

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [actualizarCantidad]{.element-name}[([Producto](Producto.html "class in com.example.model") producto,
        int cantidad)]{.parameters}
        :::

        ::: {.block}
        Actualiza la cantidad de un producto en el carrito
        :::

        Parameters:
        :   `producto` - El producto a actualizar
        :   `cantidad` - La nueva cantidad

        Returns:
        :   true si se actualizó correctamente, false si no hay
            suficiente stock
        :::

    -   ::: {#getItems() .section .detail}
        ### getItems

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[CarritoModel.ItemCarrito](CarritoModel.ItemCarrito.html "class in com.example.model")\>]{.return-type} [getItems]{.element-name}()
        :::

        ::: {.block}
        Obtiene todos los items del carrito
        :::

        Returns:
        :   Lista con todos los items del carrito
        :::

    -   ::: {#crearPedidoDesdeCarrito(int,java.lang.String) .section .detail}
        ### crearPedidoDesdeCarrito

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [crearPedidoDesdeCarrito]{.element-name}[(int clienteId,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} vehiculoMatricula)]{.parameters}
        :::

        ::: {.block}
        Obtiene todos los items del carrito
        :::

        Returns:
        :   Lista con todos los items del carrito
        :::

    -   ::: {#getTotal() .section .detail}
        ### getTotal

        ::: {.member-signature}
        [public
        static]{.modifiers} [float]{.return-type} [getTotal]{.element-name}()
        :::

        ::: {.block}
        Obtiene el total del carrito
        :::

        Returns:
        :   El total del carrito
        :::

    -   ::: {#vaciarCarrito() .section .detail}
        ### vaciarCarrito

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [vaciarCarrito]{.element-name}()
        :::

        ::: {.block}
        Vacía el carrito
        :::
        :::

    -   ::: {#estaVacio() .section .detail}
        ### estaVacio

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [estaVacio]{.element-name}()
        :::

        ::: {.block}
        Comprueba si el carrito está vacío
        :::

        Returns:
        :   true si el carrito está vacío, false en caso contrario
        :::

    -   ::: {#getNumeroItems() .section .detail}
        ### getNumeroItems

        ::: {.member-signature}
        [public
        static]{.modifiers} [int]{.return-type} [getNumeroItems]{.element-name}()
        :::

        ::: {.block}
        Obtiene el número de productos diferentes en el carrito
        :::

        Returns:
        :   Número de productos diferentes
        :::

    -   ::: {#getCantidadTotal() .section .detail}
        ### getCantidadTotal

        ::: {.member-signature}
        [public
        static]{.modifiers} [int]{.return-type} [getCantidadTotal]{.element-name}()
        :::

        ::: {.block}
        Obtiene la cantidad total de productos en el carrito
        :::

        Returns:
        :   Cantidad total de productos
        :::
    :::
:::
:::
:::
:::
