# 🪑 EL RINCON DEL MUEBLE

### DOCUMENTACION DEL PROYECTO

> **Documento:** Diseño de experiencia de usuario (UX)
> **Proyecto:** El Rincon del Mueble
> **Version:** 1.0
> **Estado:** En planificacion

---

## 📌 01. INTRODUCCION

Este documento establece la estructura de navegacion y organizacion de la plataforma web comercial El Rincon del Mueble.

Su proposito es definir como estara organizado el contenido, como podran navegar los visitantes y como se relacionaran las diferentes secciones de la plataforma.

## 🎯 02. OBJETIVO UX

Diseñar una experiencia de usuario sencilla, intuitiva y organizada que permita a los visitantes encontrar informacion, explorar proyectos y conocer los servicios del negocio sin dificultades.

Tambien se busca proporcionar una estructura independiente para la administracion del contenido de la plataforma.

## 👥 03. PERFILES DE USUARIO

### 3.1. Visitante

Persona interesada en conocer el negocio, explorar sus proyectos, consultar el catalogo y solicitar informacion.

**Necesidades:**

- Conocer el negocio.
- Consultar los servicios disponibles.
- Visualizar proyectos realizados.
- Explorar el catalogo.
- Solicitar cotizaciones o citas.
- Encontrar informacion de contacto.

### 3.2. Administrador

Persona encargada de gestionar y actualizar el contenido presentado en la pagina web.

**Necesidades:**

- Acceder al panel administrativo.
- Visualizar un resumen general.
- Gestionar proyectos.
- Gestionar servicios y catalogo.
- Actualizar informacion del sitio.
- Gestionar fotografias.

## 🗂️ 04. ARQUITECTURA DE INFORMACION

La plataforma estara dividida en dos interfaces independientes.

### 4.1. Pagina publica

| Seccion           | Funcion                                                   |
| ----------------- | --------------------------------------------------------- |
| Inicio            | Presentar el negocio y destacar su contenido principal.   |
| Nosotros          | Mostrar informacion e identidad del negocio.              |
| Servicios         | Presentar los servicios ofrecidos.                        |
| Proyectos         | Exhibir trabajos realizados por categorias.               |
| Catalogo          | Mostrar muebles y diseños disponibles.                    |
| Cotizaciones      | Facilitar solicitudes de cotizacion y citas.              |
| Contacto          | Mostrar informacion de contacto y redes sociales.         |
| Asistente virtual | Orientar a los visitantes mediante respuestas frecuentes. |

### 4.2. Panel administrativo

**Ruta de acceso:** `/admin/`

| Seccion          | Funcion                                             |
| ---------------- | --------------------------------------------------- |
| Inicio de sesion | Presentar la interfaz de acceso administrativo.     |
| Dashboard        | Mostrar un resumen general de la administracion.    |
| Proyectos        | Gestionar los proyectos publicados.                 |
| Servicios        | Gestionar los servicios presentados.                |
| Catalogo         | Gestionar los elementos del catalogo.               |
| Contenido        | Actualizar la informacion general del sitio.        |
| Fotografias      | Gestionar las imagenes utilizadas en la plataforma. |

## 🧭 05. NAVEGACION

### 5.1. Navegacion publica

- El logotipo permitira regresar a la pagina de inicio.
- El menu principal facilitara el acceso a las secciones publicas.
- Los proyectos permitiran explorar los trabajos organizados por categorias.
- Los botones de cotizacion facilitaran el acceso a los formularios.
- La seccion de contacto permitira consultar los medios de comunicacion disponibles.
- El asistente virtual estara disponible mediante un boton flotante.

### 5.2. Navegacion administrativa

- El panel administrativo tendra una estructura de navegacion independiente.
- El dashboard sera la pantalla principal despues del acceso visual.
- Cada modulo permitira acceder a su respectiva gestion.
- Se incluira una opcion para regresar a la pagina publica.

## 🔀 06. ESTRUCTURA GENERAL DEL SITIO

```text
EL RINCON DEL MUEBLE
│
├── PAGINA PUBLICA
│   │
│   ├── Inicio
│   ├── Nosotros
│   ├── Servicios
│   ├── Proyectos
│   ├── Catalogo
│   ├── Cotizaciones
│   ├── Contacto
│   └── Asistente virtual
│
└── PANEL ADMINISTRATIVO
    │
    └── /admin/
        │
        ├── Inicio de sesion
        ├── Dashboard
        ├── Proyectos
        ├── Servicios
        ├── Catalogo
        ├── Contenido
        └── Fotografias
```

## 📱 07. EXPERIENCIA MULTIDISPOSITIVO

La plataforma debera ofrecer una experiencia de navegacion adaptable a diferentes dispositivos:

- Computadoras de escritorio.
- Computadoras portatiles.
- Tablets.
- Telefonos moviles.

La organizacion del contenido y los elementos de navegacion deberan ajustarse al tamaño de cada pantalla.

## 📝 08. CONSIDERACIONES UX

- Mantener una estructura de navegacion clara.
- Evitar menus innecesariamente complejos.
- Facilitar el acceso a las acciones principales.
- Organizar los contenidos por secciones.
- Mantener separadas la pagina publica y la administracion.
- Proporcionar indicaciones claras en los formularios.
- Mantener una experiencia coherente en todos los dispositivos.

## 🔗 09. RELACION CON EL DESARROLLO

Esta estructura servira como referencia para:

- Elaborar los flujos de navegacion.
- Diseñar los wireframes.
- Preparar los mockups en Figma.
- Organizar las paginas y componentes frontend.
- Definir la navegacion entre las diferentes interfaces.

---

## 🔀 10. FLUJOS DE USUARIO

Los flujos de usuario representan los pasos que debe seguir una persona para realizar determinadas acciones dentro de la plataforma.

Su objetivo es organizar la navegacion, identificar posibles decisiones y definir como debe responder la interfaz ante cada situacion.

### 10.1. Solicitud de cotizacion

**Objetivo:** Permitir que los visitantes puedan completar una solicitud de cotizacion mediante un formulario.

**Actor principal:** Visitante o potencial cliente.

**Flujo principal:**

1. El visitante ingresa a la pagina web.
2. Accede a la seccion de cotizaciones.
3. El sistema presenta el formulario de solicitud.
4. El visitante completa los campos requeridos.
5. El visitante selecciona la opcion para enviar la solicitud.
6. El sistema valida la informacion introducida.
7. Si los datos son validos, la interfaz muestra una confirmacion demostrativa.
8. El flujo finaliza.

**Flujo alternativo:**

- Si existen campos obligatorios vacios, el sistema indica cuales deben completarse.
- Si algun dato no cumple con el formato esperado, el sistema muestra un mensaje de validacion.
- El visitante puede corregir la informacion y volver a intentar el envio.

**Resultado esperado:**

El visitante completa correctamente el formulario y recibe una confirmacion visual de que su solicitud fue registrada en la demostracion frontend.

**Restriccion:** Durante esta primera etapa, la solicitud no se almacenara en una base de datos ni sera enviada realmente al negocio.

#### Representacion del flujo

```mermaid
flowchart TD
    A[Ingresar a la pagina web] --> B[Acceder a Cotizaciones]
    B --> C[Visualizar formulario]
    C --> D[Completar informacion]
    D --> E[Enviar formulario]
    E --> F{¿Datos validos?}
    F -->|No| G[Mostrar errores]
    G --> D
    F -->|Si| H[Mostrar confirmacion]
    H --> I[Finalizar flujo]
```

### 10.2. Solicitud de cita

**Objetivo:** Permitir que los visitantes completen una solicitud para coordinar una cita con el negocio.

**Actor principal:** Visitante o potencial cliente.

**Flujo principal:**

1. El visitante ingresa a la pagina web.
2. Accede a la seccion de cotizaciones o citas.
3. Selecciona la opcion para solicitar una cita.
4. El sistema presenta el formulario correspondiente.
5. El visitante completa sus datos de contacto.
6. Selecciona una fecha y horario de preferencia.
7. Introduce informacion adicional si es necesario.
8. Envia el formulario.
9. El sistema valida los datos introducidos.
10. Si la informacion es valida, muestra una confirmacion demostrativa.
11. El flujo finaliza.

**Flujo alternativo:**

- Si existen campos obligatorios vacios, el sistema indica cuales deben completarse.
- Si la fecha o los datos introducidos no cumplen las validaciones, se muestra un mensaje de error.
- El visitante puede corregir la informacion y volver a intentar el envio.

**Resultado esperado:**

El visitante completa el formulario y recibe una confirmacion visual de que su solicitud fue registrada en la demostracion frontend.

**Restriccion:** La solicitud no sera enviada realmente al negocio ni se verificara la disponibilidad de horarios durante esta primera etapa.

#### Representacion del flujo

```mermaid
flowchart TD
    A[Ingresar a la pagina web] --> B[Acceder a Cotizaciones]
    B --> C[Seleccionar Solicitar cita]
    C --> D[Visualizar formulario]
    D --> E[Completar datos y preferencia de horario]
    E --> F[Enviar formulario]
    F --> G{¿Datos validos?}
    G -->|No| H[Mostrar errores]
    H --> E
    G -->|Si| I[Mostrar confirmacion]
    I --> J[Finalizar flujo]
```
### 10.3. Exploracion de proyectos

**Objetivo:** Permitir que los visitantes exploren los proyectos realizados por el negocio y consulten informacion sobre cada trabajo.

**Actor principal:** Visitante o potencial cliente.

**Flujo principal:**

1. El visitante ingresa a la pagina web.
2. Accede a la seccion de proyectos.
3. El sistema muestra la galeria de trabajos realizados.
4. El visitante visualiza las categorias disponibles.
5. Selecciona una categoria de su interes.
6. El sistema muestra los proyectos correspondientes.
7. El visitante selecciona un proyecto.
8. El sistema presenta los detalles y fotografias del proyecto.
9. El visitante puede regresar a la galeria y explorar otros trabajos.
10. El flujo finaliza.

**Flujo alternativo:**

- Si una categoria no contiene proyectos, el sistema muestra un mensaje indicando que no hay trabajos disponibles.
- Si no existen proyectos registrados, se muestra un mensaje informativo.
- El visitante puede regresar a la galeria y seleccionar otra categoria.

**Resultado esperado:**

El visitante puede navegar por las categorias, visualizar los proyectos y consultar sus detalles de manera organizada.

**Restriccion:** Los proyectos y sus fotografias se mostraran utilizando contenido de demostracion durante esta primera etapa frontend.

#### Representacion del flujo

```mermaid
flowchart TD
    A[Ingresar a la pagina web] --> B[Acceder a Proyectos]
    B --> C[Visualizar galeria]
    C --> D[Seleccionar categoria]
    D --> E{¿Hay proyectos disponibles?}
    E -->|No| F[Mostrar mensaje informativo]
    F --> C
    E -->|Si| G[Mostrar proyectos]
    G --> H[Seleccionar proyecto]
    H --> I[Visualizar detalles y fotografias]
    I --> J{¿Explorar otro proyecto?}
    J -->|Si| C
    J -->|No| K[Finalizar flujo]
```

### 10.4. Consulta de servicios

**Objetivo:** Permitir que los visitantes consulten los servicios ofrecidos por el negocio y visualicen informacion sobre cada uno.

**Actor principal:** Visitante o potencial cliente.

**Flujo principal:**

1. El visitante ingresa a la pagina web.
2. Accede a la seccion de servicios.
3. El sistema muestra los servicios disponibles.
4. El visitante explora las opciones presentadas.
5. Selecciona un servicio de su interes.
6. El sistema muestra la descripcion y las fotografias relacionadas con el servicio.
7. El visitante revisa la informacion.
8. Puede acceder a la seccion de cotizaciones si desea solicitar informacion sobre el servicio.
9. El flujo finaliza.

**Flujo alternativo:**

- Si no existen servicios registrados, el sistema muestra un mensaje informativo.
- Si un servicio no contiene fotografias, se muestra su informacion sin imagenes.
- El visitante puede regresar al listado y consultar otro servicio.

**Resultado esperado:**

El visitante puede explorar los servicios y consultar sus caracteristicas de manera clara y organizada.

**Restriccion:** La informacion y las fotografias se mostraran utilizando contenido de demostracion durante esta primera etapa frontend.

#### Representacion del flujo

```mermaid
flowchart TD
    A[Ingresar a la pagina web] --> B[Acceder a Servicios]
    B --> C[Visualizar servicios disponibles]
    C --> D{¿Hay servicios disponibles?}
    D -->|No| E[Mostrar mensaje informativo]
    E --> C
    D -->|Si| F[Seleccionar un servicio]
    F --> G[Visualizar descripcion y fotografias]
    G --> H{¿Desea solicitar informacion?}
    H -->|Si| I[Acceder a Cotizaciones]
    H -->|No| J[Finalizar flujo]
    I --> J
```

### 10.5. Uso del asistente virtual

**Objetivo:** Permitir que los visitantes consulten informacion sobre el negocio, sus servicios y otras secciones de la plataforma mediante un asistente virtual.

**Actor principal:** Visitante o potencial cliente.

**Flujo principal:**

1. El visitante ingresa a la pagina web.
2. Visualiza el boton flotante del asistente virtual.
3. Selecciona el boton para abrir el chatbot.
4. El sistema muestra la ventana de conversacion.
5. El visitante selecciona una consulta sugerida o escribe una pregunta.
6. El sistema analiza la consulta mediante las respuestas previamente definidas.
7. El asistente muestra una respuesta relacionada con la pregunta.
8. El visitante puede realizar otra consulta o cerrar la ventana.
9. El flujo finaliza.

**Flujo alternativo:**

- Si la consulta no coincide con las respuestas disponibles, el asistente muestra un mensaje indicando que no puede responderla.
- El visitante puede seleccionar una consulta sugerida o intentar formular otra pregunta.
- Si el visitante cierra la ventana, puede volver a abrirla mediante el boton flotante.

**Resultado esperado:**

El visitante puede utilizar el asistente virtual para encontrar informacion y recibir orientacion sobre el contenido de la plataforma.

**Restriccion:** Durante esta primera etapa, el asistente funcionara mediante respuestas previamente definidas. No tendra integracion real con inteligencia artificial.

#### Representacion del flujo

```mermaid
flowchart TD
    A[Ingresar a la pagina web] --> B[Visualizar boton flotante]
    B --> C[Abrir asistente virtual]
    C --> D[Mostrar ventana de conversacion]
    D --> E[Escribir pregunta o seleccionar sugerencia]
    E --> F{¿Existe una respuesta disponible?}
    F -->|Si| G[Mostrar respuesta]
    F -->|No| H[Mostrar mensaje alternativo]
    G --> I{¿Realizar otra consulta?}
    H --> I
    I -->|Si| E
    I -->|No| J[Cerrar asistente]
    J --> K[Finalizar flujo]
```
### 10.6. Administracion del contenido

**Objetivo:** Definir el proceso mediante el cual el administrador accedera al panel administrativo y gestionara el contenido de la plataforma.

**Actor principal:** Administrador.

**Flujo principal:**

1. El administrador accede a la ruta `/admin/`.
2. El sistema muestra la interfaz de inicio de sesion.
3. El administrador introduce sus datos de acceso.
4. Selecciona la opcion para iniciar sesion.
5. La interfaz realiza una validacion demostrativa.
6. Si los datos son validos dentro de la demostracion, muestra el dashboard.
7. El administrador selecciona el modulo que desea gestionar.
8. El sistema muestra la interfaz correspondiente.
9. El administrador realiza una accion de gestion sobre el contenido.
10. La interfaz muestra el resultado de la accion.
11. El administrador puede regresar al dashboard o seleccionar otro modulo.

**Flujo alternativo:**

- Si los campos de acceso estan vacios, la interfaz muestra mensajes de validacion.
- Si los datos no coinciden con las credenciales demostrativas, se muestra un mensaje de acceso no valido.
- Si un modulo no contiene informacion, se muestra un estado vacio.
- El administrador puede regresar al dashboard sin realizar cambios.

**Modulos disponibles:**

- Gestion de proyectos.
- Gestion de servicios.
- Gestion del catalogo.
- Gestion de contenido general.
- Gestion de fotografias.

**Resultado esperado:**

El administrador puede recorrer las diferentes secciones del panel y demostrar las operaciones de gestion de contenido mediante las interacciones frontend.

**Restriccion:** El inicio de sesion y las operaciones administrativas seran demostrativos. No existira autenticacion real ni almacenamiento permanente de los cambios.

#### Representacion del flujo


**EL RINCON DEL MUEBLE**

*Una experiencia digital organizada y centrada en el usuario.*

