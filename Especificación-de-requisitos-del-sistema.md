- Planificación general del proyecto
    - Condicionantes del entorno de desarrollo
        - Metodologia: Scrum.
        - Organización del equipo de trabajo: 
        - Herramientas y medios: 

            Durante el desarrollo se emplearán los IDE y frameworks siguientes:


            Eclipse con SpringBoot para Back-End (java).

            VsCode con Angular para Front-End (typescript-html-css).

            Como base de datos se empleará una base de datos relacional para los datos con la implementación JPA-Hibernate y una base de datos no-relacional para el almacenamiento de las imágenes y documentos en Firebase.
Para la autenticación con una autoridad externa, siguiendo del protocolo OAuth2, se empleará Firebase Y Google. Se ha barajado el empleo de Keycloack descartándose por no considerarse adecuados por los siguientes motivos: por necesitar su despliegue por parte del equipo de desarrollo.
Se empleará Github como repositorio para el código y la documentación (wiki) con la herramienta de control de versiones Git.
Mediante Github se realizará un seguimiento del flujo de trabajo del equipo y las incidencias/tareas (tablero Kanban), así como de los incrementos (hitos/milestones), relativos al proyecto mediante la gestión de los mismos a través de la herramienta.
Se empleará la herramienta Postman para la realización de pruebas con el Back.
Para las presentaciones con el cliente se empleará la herramienta Prezi.

    - Definición del MVP
        - Gestión de permisos por roles (administrador y usuaio).
        - Carga y edición de símbolos militares (administrador).
        - Consulta de símbolos (usuario).
        - Acceso web.

        **Casos de Uso**

        ![Diagrama_de_casos_de_uso](Imagenes/Casos_de_uso.png)

        **Clases de Dominio**

        ![Diagrama_de_clases](Imagenes/Diagrama_de_clases.png)

    - Plan de desarrollo.

        - Programación

        ![Programa](Imagenes/Programa2.png)

        - Interfaz de usuario

    - Pruebas y test de validación

        - En desarrollo

        - En producción

[Enlace al milestone Especificación de Requisitos del Software](https://github.com/PeterFonkel/ArmySymbology/milestone/3)