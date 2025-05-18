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
com.example.cannagrow.MenuAdminController
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[MenuAdminController]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Controlador del panel de administración de la aplicación CannaGrow.
Permite a los administradores gestionar usuarios, pedidos y productos,
además de controlar la sesión actual.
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
    `MenuAdminController()`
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
    Inicializa el controlador
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `mostrarMensaje(String titulo,  String mensaje)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Muestra un mensaje al usuario con un título y cuerpo dado.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `mostrarMensaje(String titulo,  String mensaje,  javafx.scene.control.Alert.AlertType tipo)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Muestra un mensaje al usuario con tipo personalizado.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `onInicioClick(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Vuelve a la vista principal de la aplicación.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `onLogoutClick(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Cierra la sesión del usuario y la ventana actual.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `onPedidoClick(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Maneja el evento del botón de administración de pedidos.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `onProductosClick(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Maneja el evento del botón de administración de productos.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `onRegisterClick(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Maneja el evento del botón de registro de usuarios.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `onUsuariosClick(javafx.event.ActionEvent event)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Maneja el evento del botón de administración de usuarios.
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
        ### MenuAdminController

        ::: {.member-signature}
        [public]{.modifiers} [MenuAdminController]{.element-name}()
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
        Inicializa el controlador
        :::
        :::

    -   ::: {#onRegisterClick(javafx.event.ActionEvent) .section .detail}
        ### onRegisterClick

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [onRegisterClick]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Maneja el evento del botón de registro de usuarios.
        :::

        Parameters:
        :   `event` - Evento de acción del botón.
        :::

    -   ::: {#onPedidoClick(javafx.event.ActionEvent) .section .detail}
        ### onPedidoClick

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [onPedidoClick]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Maneja el evento del botón de administración de pedidos.
        :::

        Parameters:
        :   `event` - Evento de acción del botón.
        :::

    -   ::: {#onUsuariosClick(javafx.event.ActionEvent) .section .detail}
        ### onUsuariosClick

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [onUsuariosClick]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Maneja el evento del botón de administración de usuarios.
        :::

        Parameters:
        :   `event` - Evento de acción del botón.
        :::

    -   ::: {#onLogoutClick(javafx.event.ActionEvent) .section .detail}
        ### onLogoutClick

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [onLogoutClick]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Cierra la sesión del usuario y la ventana actual.
        :::

        Parameters:
        :   `event` - Evento de acción del botón.
        :::

    -   ::: {#onInicioClick(javafx.event.ActionEvent) .section .detail}
        ### onInicioClick

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [onInicioClick]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Vuelve a la vista principal de la aplicación.
        :::

        Parameters:
        :   `event` - Evento de acción del botón.
        :::

    -   ::: {#mostrarMensaje(java.lang.String,java.lang.String) .section .detail}
        ### mostrarMensaje

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [mostrarMensaje]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} titulo,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} mensaje)]{.parameters}
        :::

        ::: {.block}
        Muestra un mensaje al usuario con un título y cuerpo dado.
        :::

        Parameters:
        :   `titulo` - Título del mensaje.
        :   `mensaje` - Contenido del mensaje.
        :::

    -   ::: {#mostrarMensaje(java.lang.String,java.lang.String,javafx.scene.control.Alert.AlertType) .section .detail}
        ### mostrarMensaje

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [mostrarMensaje]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} titulo,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} mensaje,
        javafx.scene.control.Alert.AlertType tipo)]{.parameters}
        :::

        ::: {.block}
        Muestra un mensaje al usuario con tipo personalizado.
        :::

        Parameters:
        :   `titulo` - Título del mensaje.
        :   `mensaje` - Contenido del mensaje.
        :   `tipo` - Tipo de alerta a mostrar.
        :::

    -   ::: {#onProductosClick(javafx.event.ActionEvent) .section .detail}
        ### onProductosClick

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [onProductosClick]{.element-name}[(javafx.event.ActionEvent event)]{.parameters}
        :::

        ::: {.block}
        Maneja el evento del botón de administración de productos.
        :::

        Parameters:
        :   `event` - Evento de acción del botón.
        :::
    :::
:::
:::
:::
:::
