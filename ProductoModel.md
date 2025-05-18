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
com.example.model.ProductoModel
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[ProductoModel]{.element-name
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
    `ProductoModel()`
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
    `actualizarProducto(Producto producto)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Busca productos por nombre
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<Producto>`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `buscarPorNombre(String termino)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Busca productos por nombre
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static Producto`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerPorId(int id)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtains a product by its ID
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<Producto>`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerPorTipo(String tipo)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene productos filtrados por tipo
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<String>`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerTiposDisponibles()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene todos los tipos de productos disponibles
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static List<Producto>`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `obtenerTodos()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene todos los productos de la base de datos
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
        ### ProductoModel

        ::: {.member-signature}
        [public]{.modifiers} [ProductoModel]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#obtenerTodos() .section .detail}
        ### obtenerTodos

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[Producto](Producto.html "class in com.example.model")\>]{.return-type} [obtenerTodos]{.element-name}()
        :::

        ::: {.block}
        Obtiene todos los productos de la base de datos
        :::

        Returns:
        :   Lista de productos
        :::

    -   ::: {#obtenerPorTipo(java.lang.String) .section .detail}
        ### obtenerPorTipo

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[Producto](Producto.html "class in com.example.model")\>]{.return-type} [obtenerPorTipo]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} tipo)]{.parameters}
        :::

        ::: {.block}
        Obtiene productos filtrados por tipo
        :::

        Parameters:
        :   `tipo` - El tipo de producto a filtrar

        Returns:
        :   Lista de productos del tipo especificado
        :::

    -   ::: {#obtenerTiposDisponibles() .section .detail}
        ### obtenerTiposDisponibles

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}\>]{.return-type} [obtenerTiposDisponibles]{.element-name}()
        :::

        ::: {.block}
        Obtiene todos los tipos de productos disponibles
        :::

        Returns:
        :   Lista de tipos de productos
        :::

    -   ::: {#buscarPorNombre(java.lang.String) .section .detail}
        ### buscarPorNombre

        ::: {.member-signature}
        [public
        static]{.modifiers} [[List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html "class or interface in java.util"){.external-link}\<[Producto](Producto.html "class in com.example.model")\>]{.return-type} [buscarPorNombre]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} termino)]{.parameters}
        :::

        ::: {.block}
        Busca productos por nombre
        :::

        Parameters:
        :   `termino` - Término de búsqueda

        Returns:
        :   Lista de productos que coinciden con la búsqueda
        :::

    -   ::: {#actualizarProducto(com.example.model.Producto) .section .detail}
        ### actualizarProducto

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [actualizarProducto]{.element-name}[([Producto](Producto.html "class in com.example.model") producto)]{.parameters}
        :::

        ::: {.block}
        Busca productos por nombre
        :::

        Parameters:
        :   `producto` - Término de búsqueda

        Returns:
        :   Lista de productos que coinciden con la búsqueda
        :::

    -   ::: {#obtenerPorId(int) .section .detail}
        ### obtenerPorId

        ::: {.member-signature}
        [public
        static]{.modifiers} [[Producto](Producto.html "class in com.example.model")]{.return-type} [obtenerPorId]{.element-name}[(int id)]{.parameters}
        :::

        ::: {.block}
        Obtains a product by its ID
        :::

        Parameters:
        :   `id` - The product ID to search for

        Returns:
        :   The Producto object if found, null otherwise
        :::
    :::
:::
:::
:::
:::
