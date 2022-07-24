[Enlace al milestone Estudio de viabilidad del sistema](https://github.com/PeterFonkel/ArmySymbology/milestone/2)
- Requisitos

| **Numero** | **Prioridad** | **Descripción**                                             | **MVP** | **Fuente**         |
|------------|---------------|-------------------------------------------------------------|---------|--------------------|
| 01         |       1       | CUD de símbolos, datos e imágenes (administrador)           |   ✅    |   Cliente          |
| 02         |       1       | Read de símbolos (usuario)                                  |   ✅    |   Cliente          |
| 03         |       3       | Propuesta de símbolo (usuario)                              |         |   Eq. Desarrollo   |
| 04         |       3       | Aprobar/denegar un símbolo propuesto (administrador)        |         |   Eq. Desarrollo   |
| 05         |       2       | Búsqueda de símbolos por filtro de datos                    |   ✅   |   Cliente          |
| 06         |       3       | Login con email y contraseña                                |         |   Cliente          |
| 07         |       2       | Gestión de permisos con roles (usuario y administrador)     |   ✅   |   Cliente          |
| 08         |       1       | Accesible via web sin instalación de aplicaciones de escritorio     |   ✅   |   Cliente          |

- Alternativas
    - Sistema de carpetas y archivos compartidos en Google Drive organizaos por Tipo. Descarga de la carpeta por parte del usuario para actualizar los iconos cuando necesite usarlos en planeamiento.  Los usuarios tendrán una carpeta con permiso de escritura en la que podrán agregar sus propuestas de iconos a incluir.El acceso se realiza mediante login con GMAIL (requiere cuenta GMAIL).
        - Coste: gratuito.
        - Tiempo: 2 días de organización de archivos.

    - Aplicación WEB de desarrollo propio. FrontEnd Angular, BackEnd JAVA/SPRING, Base de datos SQL en Elephant y almacenamiento de imagenes en Firebase.
        - Coste desarrollo: Un (1) desarrollador ful stack un mes, 3000 euros.
        - Coste mantenimiento: 12 euros al mes.
        - Tiempo: Un (1) mes.


- Cumplimiento de requisitos

| **Numero** | **Prioridad** | **Descripción**                                                 | **GOOGLE DRIVE** | **APP WEB**  |
|------------|---------------|-----------------------------------------------------------------|------------------|--------------|
| 01         |       1       | CUD de símbolos, datos e imágenes (administrador)               |        ✅        |      ✅      |
| 02         |       1       | Read de símbolos (usuario)                                      |        ✅        |      ✅     |
| 03         |       3       | Propuesta de símbolo (usuario)                                  |        ❓        |      ✅     |
| 04         |       3       | Aprobar/denegar un símbolo propuesto (administrador)            |        ❓        |      ✅     |
| 05         |       2       | Búsqueda de símbolos por filtro de datos                        |                  |      ✅     |
| 06         |       3       | Login con email y contraseña                                    |                  |      ✅     |
| 07         |       2       | Gestión de permisos con roles (usuario y administrador)         |        ❓        |      ✅     |
| 08         |       1       | Accesible vía web sin instalación de aplicaciones de escritorio |        ✅        |      ✅     |

    * ❓ Cumplimiento parcial del requisito.
    * ✅ Cumplimiento total del requisito.

- Matriz de decisión

| ALTERNATIVA  | USABILIDAD | PLANIFICACIÓN | RIESGOS | REQUISITOS | ESCALABILIDAD | MANTENIMIENTO | PUNTUACIÓN PONDERADA |
|--------------|------------|---------------|---------|------------|---------------|---------------|----------------------|
| Ponderación  | 0,5        | 0,5           | 1       | 1          | 0,5           | 0,5           |                      |
| GOOGLE DRIVE | 5          | 10            | 9       | 5          | 3             | 10            | 7                    |
| APP WEB      | 10         | 3             | 7       | 10         | 8             | 6             | 7,6                  |


- Reunión EVS

Aprobada la alternativa de desarrollo propio de una APP WEB.