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
[Package]{.package-label-in-type} [com.example.cannagrow](package-summary.html)
:::
:::

::: {.inheritance title="Inheritance Tree"}
[java.lang.Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}

::: {.inheritance}
com.example.cannagrow.AdminProductosController
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[AdminProductosController]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Controlador para la administración de productos. Permite visualizar,
buscar y editar la información de los productos del sistema. Facilita la
gestión del inventario a los administradores.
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
    `AdminProductosController()`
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
    `buscarProductos(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Maneja el evento de búsqueda de productos.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `guardarCambios(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Maneja el evento de guardar cambios en un producto.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `initialize()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Inicializa el controlador de administración de productos.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `recargarProductos(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Recarga todos los productos desde la base de datos.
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
        ### AdminProductosController

        ::: {.member-signature}
        [public]{.modifiers} [AdminProductosController]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#initialize() .section .detail}
        ### initialize

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [initialize]{.element-name}()
        :::

        ::: {.block}
        Inicializa el controlador de administración de productos.
        Configura las columnas de la tabla, carga los productos
        iniciales y establece los listeners para la selección de
        productos.
        :::
        :::

    -   ::: {#buscarProductos(javafx.event.ActionEvent) .section .detail}
        ### buscarProductos

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [buscarProductos]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Maneja el evento de búsqueda de productos. Filtra los productos
        según el término de búsqueda introducido por el usuario. Si el
        campo de búsqueda está vacío, muestra todos los productos.
        :::

        Parameters:
        :   `event` - El evento de acción que desencadena la búsqueda.
        :::

    -   ::: {#guardarCambios(javafx.event.ActionEvent) .section .detail}
        ### guardarCambios

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [guardarCambios]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Maneja el evento de guardar cambios en un producto. Recoge los
        datos de los campos de edición, valida los formatos numéricos y
        actualiza el producto en la base de datos. Muestra alertas
        informativas sobre el resultado de la operación.
        :::

        Parameters:
        :   `event` - El evento de acción que desencadena el guardado de
            cambios.
        :::

    -   ::: {#recargarProductos(javafx.event.ActionEvent) .section .detail}
        ### recargarProductos

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [recargarProductos]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Recarga todos los productos desde la base de datos. Actualiza la
        tabla con los datos más recientes de los productos.
        :::

        Parameters:
        :   `event` - El evento de acción que desencadena la recarga.
        :::
    :::
:::
:::
:::
:::
