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
com.example.model.DBUtil
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[DBUtil]{.element-name .type-name-label}
[extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Clase DBUtil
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
    `DBUtil()`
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
    `cerrarConexion(Connection conexion)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Cierra una conexión si no es null.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static Connection`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `getConexion()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Obtiene una nueva conexión JDBC con manejo de errores mejorado.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static boolean`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `testConnection()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Prueba la conexión a la base de datos.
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
        ### DBUtil

        ::: {.member-signature}
        [public]{.modifiers} [DBUtil]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#getConexion() .section .detail}
        ### getConexion

        ::: {.member-signature}
        [public
        static]{.modifiers} [[Connection](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html "class or interface in java.sql"){.external-link}]{.return-type} [getConexion]{.element-name}()
        throws
        [[SQLException](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/SQLException.html "class or interface in java.sql"){.external-link}]{.exceptions}
        :::

        ::: {.block}
        Obtiene una nueva conexión JDBC con manejo de errores mejorado.
        :::

        Returns:
        :   Connection abierta; el llamador debe cerrarla.

        Throws:
        :   `SQLException` - si ocurre un error al conectar.
        :::

    -   ::: {#testConnection() .section .detail}
        ### testConnection

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [testConnection]{.element-name}()
        :::

        ::: {.block}
        Prueba la conexión a la base de datos.
        :::

        Returns:
        :   true si la conexión fue exitosa, false en caso contrario.
        :::

    -   ::: {#cerrarConexion(java.sql.Connection) .section .detail}
        ### cerrarConexion

        ::: {.member-signature}
        [public
        static]{.modifiers} [void]{.return-type} [cerrarConexion]{.element-name}[([Connection](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Connection.html "class or interface in java.sql"){.external-link} conexion)]{.parameters}
        :::

        ::: {.block}
        Cierra una conexión si no es null.
        :::

        Parameters:
        :   `conexion` - la conexión a cerrar.
        :::
    :::
:::
:::
:::
:::
