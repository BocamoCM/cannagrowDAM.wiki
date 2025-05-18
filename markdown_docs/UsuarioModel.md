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
com.example.model.UsuarioModel
:::
:::

::: {#class-description .section .class-description}

------------------------------------------------------------------------

::: {.type-signature}
[public class ]{.modifiers}[UsuarioModel]{.element-name
.type-name-label} [extends
[Object](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html "class or interface in java.lang"){.external-link}]{.extends-implements}
:::

::: {.block}
Clase que representa un usuario en la aplicación. Incluye métodos para
autenticación, registro y actualización de datos del usuario.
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
    `UsuarioModel()`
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
    `boolean`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `actualizarDiscordId(int id,  String discordId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Actualiza el ID de Discord del usuario en la base de datos.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `boolean`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `actualizarFotoPerfil(int id,  String fotoPerfilUrl)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Actualiza la URL de la foto de perfil del usuario en la base de
    datos.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `UsuarioModel`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `autenticarUsuario(String nombre,  String contrasena)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Autentica a un usuario buscando primero en la tabla Empleado y luego
    en Cliente.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `String`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getDiscordId()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `String`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getEmail()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `String`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getFotoPerfilUrl()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `int`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getId()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `String`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getNombre()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `String`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getRol()`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `double`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `getSalario()`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
     
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `boolean`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `registrarCliente(String nombre,  String email,  String contrasena,  Date fechaNacimiento,  String discordId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Registra un nuevo cliente en la base de datos, incluyendo fecha de
    nacimiento.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `boolean`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `registrarUsuario(String nombre,  String email,  String contrasena,  String rol,  double salario,  String discordId)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Registra un nuevo usuario en la base de datos como Cliente o
    Empleado.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setDiscordId(String discordId)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece el ID de Discord del usuario.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setEmail(String email)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece el correo electrónico del usuario.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setFotoPerfilUrl(String fotoPerfilUrl)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece la URL de la foto de perfil del usuario.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setId(int id)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece el ID del usuario.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setNombre(String nombre)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece el nombre del usuario.
    :::
    :::

    ::: {.col-first .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setRol(String rol)`
    :::

    ::: {.col-last .odd-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece el rol del usuario.
    :::
    :::

    ::: {.col-first .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `void`
    :::

    ::: {.col-second .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    `setSalario(double salario)`
    :::

    ::: {.col-last .even-row-color .method-summary-table .method-summary-table-tab2 .method-summary-table-tab4}
    ::: {.block}
    Establece el salario del usuario.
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
        ### UsuarioModel

        ::: {.member-signature}
        [public]{.modifiers} [UsuarioModel]{.element-name}()
        :::
        :::
    :::

-   ::: {#method-detail .section .method-details}
    Method Details
    --------------

    -   ::: {#autenticarUsuario(java.lang.String,java.lang.String) .section .detail}
        ### autenticarUsuario

        ::: {.member-signature}
        [public]{.modifiers} [[UsuarioModel](UsuarioModel.html "class in com.example.model")]{.return-type} [autenticarUsuario]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} nombre,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} contrasena)]{.parameters}
        :::

        ::: {.block}
        Autentica a un usuario buscando primero en la tabla Empleado y
        luego en Cliente.
        :::

        Parameters:
        :   `nombre` - Nombre del usuario.
        :   `contrasena` - Contraseña ingresada.

        Returns:
        :   El objeto UsuarioModel si la autenticación fue exitosa, null
            si falló.
        :::

    -   ::: {#registrarUsuario(java.lang.String,java.lang.String,java.lang.String,java.lang.String,double,java.lang.String) .section .detail}
        ### registrarUsuario

        ::: {.member-signature}
        [public]{.modifiers} [boolean]{.return-type} [registrarUsuario]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} nombre,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} email,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} contrasena,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} rol,
        double salario,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} discordId)]{.parameters}
        :::

        ::: {.block}
        Registra un nuevo usuario en la base de datos como Cliente o
        Empleado.
        :::

        Parameters:
        :   `nombre` - Nombre del usuario.
        :   `email` - Correo electrónico.
        :   `contrasena` - Contraseña en texto plano (será hasheada).
        :   `rol` - Rol del usuario (Cliente o Empleado).
        :   `salario` - Salario del empleado (0 para Cliente).
        :   `discordId` - ID de Discord (opcional).

        Returns:
        :   true si el registro fue exitoso, false en caso contrario.
        :::

    -   ::: {#registrarCliente(java.lang.String,java.lang.String,java.lang.String,java.sql.Date,java.lang.String) .section .detail}
        ### registrarCliente

        ::: {.member-signature}
        [public]{.modifiers} [boolean]{.return-type} [registrarCliente]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} nombre,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} email,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} contrasena,
        [Date](https://docs.oracle.com/en/java/javase/21/docs/api/java.sql/java/sql/Date.html "class or interface in java.sql"){.external-link} fechaNacimiento,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} discordId)]{.parameters}
        :::

        ::: {.block}
        Registra un nuevo cliente en la base de datos, incluyendo fecha
        de nacimiento.
        :::

        Parameters:
        :   `nombre` - Nombre del cliente.
        :   `email` - Correo electrónico.
        :   `contrasena` - Contraseña en texto plano (será hasheada).
        :   `fechaNacimiento` - Fecha de nacimiento del cliente.
        :   `discordId` - ID de Discord (opcional).

        Returns:
        :   true si el registro fue exitoso, false en caso contrario.
        :::

    -   ::: {#actualizarFotoPerfil(int,java.lang.String) .section .detail}
        ### actualizarFotoPerfil

        ::: {.member-signature}
        [public]{.modifiers} [boolean]{.return-type} [actualizarFotoPerfil]{.element-name}[(int id,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} fotoPerfilUrl)]{.parameters}
        :::

        ::: {.block}
        Actualiza la URL de la foto de perfil del usuario en la base de
        datos.
        :::

        Parameters:
        :   `id` - ID del usuario.
        :   `fotoPerfilUrl` - Nueva URL de la foto de perfil.

        Returns:
        :   true si la actualización fue exitosa, false en caso
            contrario.
        :::

    -   ::: {#actualizarDiscordId(int,java.lang.String) .section .detail}
        ### actualizarDiscordId

        ::: {.member-signature}
        [public]{.modifiers} [boolean]{.return-type} [actualizarDiscordId]{.element-name}[(int id,
        [String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} discordId)]{.parameters}
        :::

        ::: {.block}
        Actualiza el ID de Discord del usuario en la base de datos.
        :::

        Parameters:
        :   `id` - ID del usuario.
        :   `discordId` - Nuevo ID de Discord (puede ser null o vacío).

        Returns:
        :   true si la actualización fue exitosa, false en caso
            contrario.
        :::

    -   ::: {#getNombre() .section .detail}
        ### getNombre

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getNombre]{.element-name}()
        :::

        Returns:
        :   Nombre del usuario.
        :::

    -   ::: {#setNombre(java.lang.String) .section .detail}
        ### setNombre

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setNombre]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} nombre)]{.parameters}
        :::

        ::: {.block}
        Establece el nombre del usuario.
        :::

        Parameters:
        :   `nombre` - Nombre a asignar.
        :::

    -   ::: {#getEmail() .section .detail}
        ### getEmail

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getEmail]{.element-name}()
        :::

        Returns:
        :   Correo electrónico del usuario.
        :::

    -   ::: {#setEmail(java.lang.String) .section .detail}
        ### setEmail

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setEmail]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} email)]{.parameters}
        :::

        ::: {.block}
        Establece el correo electrónico del usuario.
        :::

        Parameters:
        :   `email` - Correo electrónico a asignar.
        :::

    -   ::: {#getRol() .section .detail}
        ### getRol

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getRol]{.element-name}()
        :::

        Returns:
        :   Rol del usuario (Cliente o Empleado).
        :::

    -   ::: {#setRol(java.lang.String) .section .detail}
        ### setRol

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setRol]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} rol)]{.parameters}
        :::

        ::: {.block}
        Establece el rol del usuario.
        :::

        Parameters:
        :   `rol` - Rol a asignar.
        :::

    -   ::: {#getSalario() .section .detail}
        ### getSalario

        ::: {.member-signature}
        [public]{.modifiers} [double]{.return-type} [getSalario]{.element-name}()
        :::

        Returns:
        :   Salario del usuario.
        :::

    -   ::: {#setSalario(double) .section .detail}
        ### setSalario

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setSalario]{.element-name}[(double salario)]{.parameters}
        :::

        ::: {.block}
        Establece el salario del usuario.
        :::

        Parameters:
        :   `salario` - Salario a asignar.
        :::

    -   ::: {#getId() .section .detail}
        ### getId

        ::: {.member-signature}
        [public]{.modifiers} [int]{.return-type} [getId]{.element-name}()
        :::

        Returns:
        :   ID único del usuario.
        :::

    -   ::: {#setId(int) .section .detail}
        ### setId

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setId]{.element-name}[(int id)]{.parameters}
        :::

        ::: {.block}
        Establece el ID del usuario.
        :::

        Parameters:
        :   `id` - ID a asignar.
        :::

    -   ::: {#getFotoPerfilUrl() .section .detail}
        ### getFotoPerfilUrl

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getFotoPerfilUrl]{.element-name}()
        :::

        Returns:
        :   URL de la foto de perfil del usuario.
        :::

    -   ::: {#setFotoPerfilUrl(java.lang.String) .section .detail}
        ### setFotoPerfilUrl

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setFotoPerfilUrl]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} fotoPerfilUrl)]{.parameters}
        :::

        ::: {.block}
        Establece la URL de la foto de perfil del usuario.
        :::

        Parameters:
        :   `fotoPerfilUrl` - URL de la foto a asignar.
        :::

    -   ::: {#getDiscordId() .section .detail}
        ### getDiscordId

        ::: {.member-signature}
        [public]{.modifiers} [[String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link}]{.return-type} [getDiscordId]{.element-name}()
        :::

        Returns:
        :   ID de Discord del usuario.
        :::

    -   ::: {#setDiscordId(java.lang.String) .section .detail}
        ### setDiscordId

        ::: {.member-signature}
        [public]{.modifiers} [void]{.return-type} [setDiscordId]{.element-name}[([String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html "class or interface in java.lang"){.external-link} discordId)]{.parameters}
        :::

        ::: {.block}
        Establece el ID de Discord del usuario.
        :::

        Parameters:
        :   `discordId` - ID de Discord a asignar.
        :::
    :::
:::
:::
:::
:::
