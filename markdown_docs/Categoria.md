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
com.example.model.Categoria
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[Categoria]{.element-name .type-name-label}
[extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Representa una categoría dentro de la aplicación. Una categoría está
compuesta por un nombre descriptivo y una URL de imagen asociada. Esta
clase puede utilizarse, por ejemplo, para clasificar productos, eventos
u otras entidades visuales que requieran una presentación con imagen.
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
    `Categoria(String nombre,  String imageUrl)`
    :::

    ::: {.col-last .even-row-color}
    ::: {.block}
    Crea una nueva categoría con el nombre e imagen proporcionados.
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
    `String`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getImageUrl()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Obtiene la URL de la imagen asociada a la categoría.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `String`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getNombre()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Obtiene el nombre de la categoría.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setImageUrl(String imageUrl)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece la URL de la imagen asociada a la categoría.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setNombre(String nombre)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece el nombre de la categoría.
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

    -   ::: {#<init>(java.lang.String,java.lang.String) .section .detail}
        ### Categoria

        ::: {.member-signature}
        [public]{.modifiers} [Categoria]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} nombre,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} imageUrl)]{.parameters}
        :::

        ::: {.block}
        Crea una nueva categoría con el nombre e imagen proporcionados.
        :::

        Parameters:
        :   `nombre` - El nombre de la categoría.
        :   `imageUrl` - La URL de la imagen asociada a la categoría.
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#getNombre() .section .detail}
        ### getNombre

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getNombre]{.element-name}()
        :::

        ::: {.block}
        Obtiene el nombre de la categoría.
        :::

        Returns:
        :   El nombre de la categoría.
        :::

    -   ::: {#getImageUrl() .section .detail}
        ### getImageUrl

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getImageUrl]{.element-name}()
        :::

        ::: {.block}
        Obtiene la URL de la imagen asociada a la categoría.
        :::

        Returns:
        :   La URL de la imagen.
        :::

    -   ::: {#setNombre(java.lang.String) .section .detail}
        ### setNombre

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setNombre]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} nombre)]{.parameters}
        :::

        ::: {.block}
        Establece el nombre de la categoría.
        :::

        Parameters:
        :   `nombre` - El nuevo nombre de la categoría.
        :::

    -   ::: {#setImageUrl(java.lang.String) .section .detail}
        ### setImageUrl

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setImageUrl]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} imageUrl)]{.parameters}
        :::

        ::: {.block}
        Establece la URL de la imagen asociada a la categoría.
        :::

        Parameters:
        :   `imageUrl` - La nueva URL de la imagen.
        :::
    :::
:::
:::
:::
:::
