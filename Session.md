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
com.example.model.Session
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[Session]{.element-name .type-name-label}
[extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Clase de utilidad para gestionar la sesión actual del usuario en la
aplicación. Permite registrar, obtener y cerrar sesiones, y registra la
información en la base de datos.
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
    `Session()`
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
    `cerrarSesion()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Cierra la sesión del usuario actual y actualiza la base de datos
    para reflejar el cierre.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `cerrarSesionEnBD(UsuarioModel usuario)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Marca como finalizada en la base de datos la sesión activa del
    usuario.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static UsuarioModel`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `getUsuarioActual()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene el usuario que está actualmente conectado.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `setUsuarioActual(UsuarioModel usuario)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Establece el usuario actualmente conectado y registra su sesión en
    la base de datos.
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
        ### Session

        ::: {.member-signature}
        [public]{.modifiers} [Session]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#setUsuarioActual(com.example.model.UsuarioModel) .section .detail}
        ### setUsuarioActual

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [setUsuarioActual]{.element-name}[([UsuarioModel](UsuarioModel.html "class in com.example.model") usuario)]{.parameters}
        :::

        ::: {.block}
        Establece el usuario actualmente conectado y registra su sesión
        en la base de datos.
        :::

        Parameters:
        :   `usuario` - El usuario que inicia sesión
        :::

    -   ::: {#getUsuarioActual() .section .detail}
        ### getUsuarioActual

        ::: {.member-signature}
        [public
        static]{.modifiers} [[UsuarioModel](UsuarioModel.html "class in com.example.model")]{.return-type} [getUsuarioActual]{.element-name}()
        :::

        ::: {.block}
        Obtiene el usuario que está actualmente conectado.
        :::

        Returns:
        :   El usuario actualmente en sesión, o null si no hay sesión
            activa
        :::

    -   ::: {#cerrarSesion() .section .detail}
        ### cerrarSesion

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [cerrarSesion]{.element-name}()
        :::

        ::: {.block}
        Cierra la sesión del usuario actual y actualiza la base de datos
        para reflejar el cierre.
        :::
        :::

    -   ::: {#cerrarSesionEnBD(com.example.model.UsuarioModel) .section .detail}
        ### cerrarSesionEnBD

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [cerrarSesionEnBD]{.element-name}[([UsuarioModel](UsuarioModel.html "class in com.example.model") usuario)]{.parameters}
        :::

        ::: {.block}
        Marca como finalizada en la base de datos la sesión activa del
        usuario.
        :::

        Parameters:
        :   `usuario` - El usuario cuya sesión se está cerrando
        :::
    :::
:::
:::
:::
:::
