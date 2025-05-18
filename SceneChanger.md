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
com.example.cannagrow.SceneChanger
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[SceneChanger]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Utilidad para cambiar entre escenas de la aplicación. Maneja la carga de
archivos FXML y hojas de estilo.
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
    `SceneChanger()`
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
    `changeScene(String fxmlPath,  javafx.stage.Stage stage)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Cambia la escena actual por una nueva basada en el archivo FXML
    proporcionado.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static boolean`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `changeScene(String fxmlPath,  javafx.stage.Stage stage,  String title)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Sobrecarga que permite especificar un título para la ventana.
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
        ### SceneChanger

        ::: {.member-signature}
        [public]{.modifiers} [SceneChanger]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#changeScene(java.lang.String,javafx.stage.Stage) .section .detail}
        ### changeScene

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [changeScene]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} fxmlPath,
        javafx.stage.Stage stage)]{.parameters}
        :::

        ::: {.block}
        Cambia la escena actual por una nueva basada en el archivo FXML
        proporcionado.
        :::

        Parameters:
        :   `fxmlPath` - Ruta al archivo FXML
        :   `stage` - Stage donde se cargará la nueva escena

        Returns:
        :   true si el cambio de escena fue exitoso, false en caso
            contrario
        :::

    -   ::: {#changeScene(java.lang.String,javafx.stage.Stage,java.lang.String) .section .detail}
        ### changeScene

        ::: {.member-signature}
        [public
        static]{.modifiers} [boolean]{.return-type} [changeScene]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} fxmlPath,
        javafx.stage.Stage stage,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} title)]{.parameters}
        :::

        ::: {.block}
        Sobrecarga que permite especificar un título para la ventana.
        :::

        Parameters:
        :   `fxmlPath` - Ruta al archivo FXML
        :   `stage` - Stage donde se cargará la nueva escena
        :   `title` - Título para la ventana

        Returns:
        :   true si el cambio de escena fue exitoso, false en caso
            contrario
        :::
    :::
:::
:::
:::
:::
