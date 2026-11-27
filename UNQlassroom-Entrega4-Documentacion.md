# Entrega 4 - UNQlassroom

## Resumen Ejecutivo

### Qué se agregó/modificó en esta iteración

En esta cuarta entrega, UNQlassroom consolida las capacidades de trabajo colaborativo del cuerpo docente, fortalece la identidad institucional de los usuarios, habilita la interoperabilidad con herramientas de gestión académica externas y eleva la accesibilidad visual de la plataforma.

Las funcionalidades desarrolladas en esta iteración incluyen:

- **Gestión Colaborativa del Equipo Docente**, permitiendo invitar, sumar y dar de baja a múltiples profesores en un curso con simetría operativa total para la administración de tareas, alumnos, correcciones y notas, incorporando una pestaña dedicada "Docentes" con estados en GitHub y salvaguardas para garantizar que ningún curso quede desprovisto de docentes a cargo.
- **Datos Extendidos de Identidad y Contacto**, integrando en la sección "Mis Datos" la carga, edición y validación estricta del número de DNI y correo electrónico de contacto para docentes y alumnos, garantizando la consistencia y unicidad requerida para la confección de actas universitarias.
- **Exportación de Planillas a Excel (.xlsx)**, proveyendo un mecanismo automatizado accesible desde el menú contextual del curso para generar y descargar un libro de cálculo oficial con la nómina de estudiantes, estados de cursada, notas por asignación y promedios calculados, presentado bajo un diseño visual profesional.
- **Soporte Integral de Modo Claro y Modo Oscuro**, incorporando un control interactivo (toggle) dentro del menú de usuario para alternar instantáneamente la apariencia visual de la aplicación, optimizando contrastes en KPIs, tarjetas y badges para reducir la fatiga visual.

### Decisiones tomadas

#### Modelo de co-responsabilidad docente simétrica y preservación del invariante del curso
Para reflejar la dinámica real de las cátedras universitarias (compuestas por profesores titulares, adjuntos y auxiliares), se evolucionó el modelo de dominio desde un propietario único (*owner*) hacia una colección Many-to-Many (`cursos_docentes`). Cualquier docente vinculado al curso adquiere de forma transparente los mismos privilegios de gestión. Asimismo, se implementó como regla de negocio crítica la imposibilidad de dejar un curso sin docentes.

#### Exportación directa a Excel con formato listo para usar
En vez de optar por un archivo de texto plano (como CSV) que requiera pasos adicionales de configuración o importación por parte del profesor, se eligió generar directamente una planilla Excel (.xlsx). La misma se diseñó con un formato visual claro y ordenado, incluyendo datos de contacto, estados de entrega diferenciados, calificaciones y promedios calculados automáticamente, permitiendo a los docentes volcar las notas a las actas institucionales o guardarlas de forma offline sin necesidad de editar la planilla manualmente.

#### Validación y consistencia de datos para actas académicas
Dado que GitHub no provee información administrativa formal, se incorporó la carga y edición de DNI y correo electrónico dentro de "Mis Datos". Con el fin de evitar registros erróneos, cuentas duplicadas o inconsistencias al momento de identificar a los estudiantes, se fijaron validaciones claras: el DNI debe tener entre 7 y 8 dígitos y ser único en el sistema, mientras que el correo electrónico debe tener un formato válido y pertenecer a dominios habituales (.com o .com.ar), asegurando la veracidad de la información para los registros de la materia.

#### Preferencia visual accesible y adaptable (Modo Claro / Modo Oscuro)
Para acompañar a los usuarios durante sesiones prolongadas de corrección o estudio frente a la pantalla, se decidió incorporar la alternancia de modo claro y oscuro a través de un control simple en el menú personal. La decisión se enfocó en garantizar un contraste óptimo que no perjudique la lectura de componentes clave (como badges de entrega, tarjetas de métricas y notas), guardando la preferencia del usuario para que se mantenga activa en sus siguientes visitas sin requerir configuraciones adicionales.

---

# User Stories

## US184 - Añadir profesores al curso

### Actor/es
- Docente

### Funcionalidad
Como docente de un curso, quiero invitar y agregar otros profesores al equipo docente, para poder gestionar asignaciones, alumnos, entregas y correcciones de manera colaborativa.

### Valor aportado
Permite el dictado conjunto de materias entre múltiples profesores, auxiliares y ayudantes de cátedra, distribuyendo equitativamente la carga de corrección, seguimiento de entregas y configuración de tareas sin requerir cuentas compartidas ni delegación externa de credenciales.

### Criterios de aceptación
- En la vista del curso, debe existir la tab "Docentes".
- Dicha tab debe ser estructuralmente igual a la tab "Alumnos", con su botón para agregar docentes, y también la muestra del listado de docentes junto con su estado en la organización de github y un botón "Dar de baja".
- Cualquier docente añadido al curso adquiere los mismos permisos operativos que el docente que creó el curso.
- Cada docente en el listado dispone de una acción para "Dar de baja" (removerlo del curso), pero un curso debe tener siempre al menos un docente. Si queda un solo docente en el curso:
  - El backend debe impedir la eliminación arrojando un error.
  - El frontend debe deshabilitar visualmente el botón de baja.

---

## US175 - Completar datos extendidos

### Actor/es
- Usuario (Docente / Alumno)

### Funcionalidad
Como usuario (docente o alumno), quiero poder cargar y editar mi número de DNI y correo electrónico de contacto en la sección "Mis Datos", para que mi perfil esté completo y los docentes puedan identificarme correctamente en planillas y actas académicas.

### Valor aportado
Cierra la brecha entre la identidad técnica provista por GitHub y los registros académicos universitarios, facilitando la individualización inequívoca de estudiantes y profesores para trámites, actas de cursada y comunicación directa.

### Criterios de aceptación
- Debe existir un campo "Correo electrónico" dentro de la sección "Mis datos".
- Se debe validar que el correo introducido sea válido, verificando que no haya sido registrado en otra cuenta, y que posea el símbolo "@" y finalice con ".com" o ".com.ar".
- Debe existir un campo "DNI" dentro de la sección "Mis datos".
- Se debe validar que el dni introducido sea válido, verificando que no haya sido registrado en otra cuenta, y que contenga como entre 7 y 8 carácteres.

---

## US174 - Exportar planilla a Excel

### Actor/es
- Docente

### Funcionalidad
Como docente de un curso en UNQlassroom, quiero descargar una planilla en formato Excel (.xlsx) con la lista de estudiantes, asignaciones y sus calificaciones, para llevar un registro offline, realizar análisis de rendimiento o volcar las notas a las actas académicas institucionales.

### Valor aportado
Simplifica la administración académica formal al automatizar el consolidado de desempeño del curso en un archivo estándar, eliminando la transcripción manual de notas y resguardando los respaldos históricos fuera de línea.

### Criterios de aceptación
- En la vista del curso, dentro del menú de opciones, debe figurar la opción de "Exportar".
- La opción exportar debe abrir una modal debe abrir un modal de confirmación que indique qué se va a descargar y cuente con los botones "Cancelar" y "Confirmar / Exportar".
- Al confirmar la exportación, se debe descargar un archivo .xlsx nombrado con el formato `curso_[nombreCurso]_unqlassroom.xlsx`.
- El archivo .xlsx debe contener la lista de estudiantes, junto con las asignaciones y calificaciones obtenidas.

---

## US176 - Alternar modo claro y oscuro

### Actor/es
- Usuario (Docente / Alumno)

### Funcionalidad
Como usuario, quiero poder alternar entre Modo Claro / Modo Oscuro desde la barra de menú del usuario, para navegar y leer el contenido de la plataforma con mayor comodidad, reduciendo la fatiga visual y mejorando el contraste.

### Valor aportado
Mejora la accesibilidad y la experiencia del usuario final adaptando la luminosidad de la aplicación a distintos contextos de iluminación y preferencias ergonómicas, promoviendo sesiones de lectura y corrección prolongadas más confortables.

### Criterios de aceptación
- Debe existir un toggle dentro del menú del usuario con el subtexto "Alternar modo", que al clickearlo alterne la visual de la web.
