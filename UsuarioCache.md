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
com.example.cannagrow.UsuarioCache
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[UsuarioCache]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Clase para cachear datos de usuarios (clientes), evitando múltiples
consultas a la base de datos.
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
    `UsuarioCache()`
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
    `static void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `agregarCliente(int clienteId,  String nombreCliente)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Agrega o actualiza un cliente en la cache.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static boolean`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `existeCliente(int clienteId)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Verifica si el cliente ya existe en la cache.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static String`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `getNombreCliente(int clienteId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene el nombre del cliente por su ID desde la cache.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `limpiarCache()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Limpia toda la cache.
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
        ### UsuarioCache

        ::: {.member-signature}
        [public]{.modifiers} [UsuarioCache]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#getNombreCliente(int) .section .detail}
        ### getNombreCliente

        ::: {.member-signature}
        [public
        static]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getNombreCliente]{.element-name}[(int clienteId)]{.parameters}
        :::

        ::: {.block}
        Obtiene el nombre del cliente por su ID desde la cache. Si no
        está en cache, retorna un valor por defecto.
        :::

        Parameters:
        :   `clienteId` - id del cliente

        Returns:
        :   nombre del cliente o \"Desconocido\" si no existe en cache
        :::

    -   ::: {#agregarCliente(int,java.lang.String) .section .detail}
        ### agregarCliente

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [agregarCliente]{.element-name}[(int clienteId,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} nombreCliente)]{.parameters}
        :::

        ::: {.block}
        Agrega o actualiza un cliente en la cache.
        :::

        Parameters:
        :   `clienteId` - id del cliente
        :   `nombreCliente` - nombre del cliente
        :::

    -   ::: {#existeCliente(int) .section .detail}
        ### existeCliente

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [existeCliente]{.element-name}[(int clienteId)]{.parameters}
        :::

        ::: {.block}
        Verifica si el cliente ya existe en la cache.
        :::

        Parameters:
        :   `clienteId` - id del cliente

        Returns:
        :   true si existe, false si no
        :::

    -   ::: {#limpiarCache() .section .detail}
        ### limpiarCache

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [limpiarCache]{.element-name}()
        :::

        ::: {.block}
        Limpia toda la cache.
        :::
        :::
    :::
:::
:::
:::
:::
