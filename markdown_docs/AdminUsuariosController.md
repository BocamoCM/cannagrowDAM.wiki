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
[Package]{.package-label-in-type} [com.example.cannagrow](package-summary.html)
:::
:::

::: {.inheritance title="Inheritance Tree"}
[java.lang.Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}

::: {.inheritance}
com.example.cannagrow.AdminUsuariosController
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[AdminUsuariosController]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Controlador para la vista de administración de usuarios. Permite a un
gerente gestionar empleados y clientes mediante filtros, edición,
eliminación y estadísticas. Carga datos desde la base de datos y
presenta una interfaz interactiva con filtros y botones de acción.
Acceso limitado a usuarios con rol \"Gerente\". FXML asociado:
/com/example/cannagrow/admin-usuarios.fxml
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
    `AdminUsuariosController.UsuarioTablaModel`
    :::

    ::: {.col-last .even-row-color}
    ::: {.block}
    Modelo de datos utilizado para mostrar los usuarios en la tabla de
    administración.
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
    `AdminUsuariosController()`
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
    `initialize()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Inicializa la interfaz de administración de usuarios.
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
        ### AdminUsuariosController

        ::: {.member-signature}
        [public]{.modifiers} [AdminUsuariosController]{.element-name}()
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
        Inicializa la interfaz de administración de usuarios. Verifica
        permisos, configura la tabla, filtros, eventos y carga los datos
        iniciales.
        :::
        :::
    :::
:::
:::
:::
:::
