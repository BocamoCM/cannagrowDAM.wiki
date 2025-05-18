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
    -   [Enum Constants](#enum-constant-summary)
    -   Field
    -   [Method](#method-summary)

-   Detail:

    -   [Enum Constants](#enum-constant-detail)
    -   Field
    -   [Method](#method-detail)
:::

::: {.sub-nav}
::: {#navbar-sub-list}
-   Summary: 
-   [Nested](#nested-class-summary) \| 
-   [Enum Constants](#enum-constant-summary) \| 
-   Field \| 
-   [Method](#method-summary)

```{=html}
<!-- -->
```
-   Detail: 
-   [Enum Constants](#enum-constant-detail) \| 
-   Field \| 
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
[java.lang.Enum](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html "class or interface in java.lang"){.external-link}\<[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")\>

::: {.inheritance}
com.example.model.PedidoModel.EstadoPedido
:::
:::
:::

::: {#class-description .section .class-description}

All Implemented Interfaces:
:   `Serializable`, `Comparable<PedidoModel.EstadoPedido>`, `Constable`

```{=html}
<!-- -->
```

Enclosing class:
:   `PedidoModel`

------------------------------------------------------------------------

::: {.type-signature}
[public static enum
]{.modifiers}[PedidoModel.EstadoPedido]{.element-name .type-name-label}
[extends
[Enum](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html "class or interface in java.lang"){.external-link}\<[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")\>]{.extends-implements}
:::

::: {.block}
Enumeración que representa los posibles estados de un pedido.
:::
:::

::: {.section .summary}
-   ::: {#nested-class-summary .section .nested-class-summary}
    Nested Class Summary
    --------------------

    ::: {.inherited-list}
    Nested classes/interfaces inherited from class java.lang.[Enum](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html "class or interface in java.lang"){.external-link} {#nested-classes-inherited-from-class-java.lang.Enum}
    ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

    `Enum.EnumDesc<E extends Enum<E>>`
    :::
    :::

-   ::: {#enum-constant-summary .section .constants-summary}
    Enum Constant Summary
    ---------------------

    ::: {.caption}
    Enum Constants
    :::

    ::: {.summary-table .two-column-summary}
    ::: {.table-header .col-first}
    Enum Constant
    :::

    ::: {.table-header .col-last}
    Description
    :::

    ::: {.col-first .even-row-color}
    `CANCELADO`
    :::

    ::: {.col-last .even-row-color}
     
    :::

    ::: {.col-first .odd-row-color}
    `ENTREGADO`
    :::

    ::: {.col-last .odd-row-color}
     
    :::

    ::: {.col-first .even-row-color}
    `ENVIADO`
    :::

    ::: {.col-last .even-row-color}
     
    :::

    ::: {.col-first .odd-row-color}
    `PENDIENTE`
    :::

    ::: {.col-last .odd-row-color}
     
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

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static PedidoModel.EstadoPedido`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `fromString(String estadoStr)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Devuelve una instancia de EstadoPedido a partir de una cadena.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `String`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getEstado()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Obtiene el nombre del estado.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static PedidoModel.EstadoPedido`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `valueOf(String name)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Returns the enum constant of this class with the specified name.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `static PedidoModel.EstadoPedido[]`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    `values()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab1 .method-summary-table-tab4}
    ::: {.block}
    Returns an array containing the constants of this enum class, in the
    order they are declared.
    :::
    :::
    :::
    :::
    :::

    ::: {.inherited-list}
    ### Methods inherited from class java.lang.[Enum](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html "class or interface in java.lang"){.external-link} {#methods-inherited-from-class-java.lang.Enum}

    `clone, compareTo, describeConstable, equals, finalize, getDeclaringClass, hashCode, name, ordinal, toString, valueOf`
    :::

    ::: {.inherited-list}
    ### Methods inherited from class java.lang.[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link} {#methods-inherited-from-class-java.lang.Object}

    `getClass, notify, notifyAll, wait, wait, wait`
    :::
    :::
:::

::: {.section .details}
-   ::: {#enum-constant-detail .section .constant-details}
    Enum Constant Details
    ---------------------

    -   ::: {#PENDIENTE .section .detail}
        ### PENDIENTE

        ::: {.member-signature}
        [public static
        final]{.modifiers} [[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")]{.return-type} [PENDIENTE]{.element-name}
        :::
        :::

    -   ::: {#ENVIADO .section .detail}
        ### ENVIADO

        ::: {.member-signature}
        [public static
        final]{.modifiers} [[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")]{.return-type} [ENVIADO]{.element-name}
        :::
        :::

    -   ::: {#ENTREGADO .section .detail}
        ### ENTREGADO

        ::: {.member-signature}
        [public static
        final]{.modifiers} [[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")]{.return-type} [ENTREGADO]{.element-name}
        :::
        :::

    -   ::: {#CANCELADO .section .detail}
        ### CANCELADO

        ::: {.member-signature}
        [public static
        final]{.modifiers} [[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")]{.return-type} [CANCELADO]{.element-name}
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#values() .section .detail}
        ### values

        ::: {.member-signature}
        [public
        static]{.modifiers} [[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")\[\]]{.return-type} [values]{.element-name}()
        :::

        ::: {.block}
        Returns an array containing the constants of this enum class, in
        the order they are declared.
        :::

        Returns:
        :   an array containing the constants of this enum class, in the
            order they are declared
        :::

    -   ::: {#valueOf(java.lang.String) .section .detail}
        ### valueOf

        ::: {.member-signature}
        [public
        static]{.modifiers} [[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")]{.return-type} [valueOf]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} name)]{.parameters}
        :::

        ::: {.block}
        Returns the enum constant of this class with the specified name.
        The string must match *exactly* an identifier used to declare an
        enum constant in this class. (Extraneous whitespace characters
        are not permitted.)
        :::

        Parameters:
        :   `name` - the name of the enum constant to be returned.

        Returns:
        :   the enum constant with the specified name

        Throws:
        :   `IllegalArgumentException` - if this enum class has no
            constant with the specified name
        :   `NullPointerException` - if the argument is null
        :::

    -   ::: {#getEstado() .section .detail}
        ### getEstado

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getEstado]{.element-name}()
        :::

        ::: {.block}
        Obtiene el nombre del estado.
        :::

        Returns:
        :   Estado en formato String.
        :::

    -   ::: {#fromString(java.lang.String) .section .detail}
        ### fromString

        ::: {.member-signature}
        [public
        static]{.modifiers} [[PedidoModel.EstadoPedido](PedidoModel.EstadoPedido.html "enum class in com.example.model")]{.return-type} [fromString]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} estadoStr)]{.parameters}
        :::

        ::: {.block}
        Devuelve una instancia de EstadoPedido a partir de una cadena.
        :::

        Parameters:
        :   `estadoStr` - Cadena del estado.

        Returns:
        :   Instancia correspondiente de EstadoPedido, o null si no
            coincide.
        :::
    :::
:::
:::
:::
:::
