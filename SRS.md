> Este es un párrafo de ayuda para guiar en la confección del documento de especificación de requerimientos.
El documento finalizado no debería contener ninguno de los párrafos de ayuda.

# Especificación de requisitos de software
**Proyecto: NOMBRE+DEL+PROYECTO**

# 1. Introducción
Este documento es una Especificación de Requerimientos Software (ERS) del
“Sistema de Control de Vacunación” (SCV), desarrollado para la Facultad de Medicina de la
Universidad Nacional de La Plata.

## 1.1. Propósito
El propósito de este documento es definir los requerimientos funcionales y no
funcionales del sistema para la implementación de una aplicación WEB que permitirá
validar el cumplimiento del régimen de vacunación obligatorio de los inscriptos,
docentes y no docentes en la Facultad de Medicina y permitir a éstos visualizar el
resultado de la validación, así como también permitirá al administrador y al
coordinador del sistema realizar estadísticas y reportes de la información obtenida de
los usuarios en el sistema.
Éste documento está dirigido al Departamento de Informática de la Facultad
de Medicina y a la Dra. Silvia González Ayala, docente de esta unidad académica.

## 1.2. Alcance
El sistema a desarrollar será una aplicación que funcionará en un entorno
WEB, que permitirá a la Doctora controlar el calendario de vacunación obligatorio de
los usuarios visitantes (docentes y no docentes) de la Facultad de Medicina de la UNLP
y llevar un registro de los mismos, también permitirá a los alumnos, docentes y no
docentes ingresar al sistema y visualizar el resultado de vacunación de cada uno de
ellos.
El sistema permitirá manejo de reportes (usuario que cumplen con el
calendario de vacunación obligatoria) y estadísticas (porcentaje de usuarios que

cumplen con el calendario de vacunación obligatoria y/o alguna vacuna específica no
obligatoria) por parte de los administradores y coordinadores.

## 1.3. Personal involucrado
> Esta sección define el personal involucrado en el desarrollo del documento y el proyecto de software en general

## 1.4. Definiciones acrónimos y abreviaturas
Requerimientos Funcional: Una función del sistema de software o sus
componentes.
- Requerimientos No Funcional: Todos los requerimientos que describen
características del funcionamiento del sistema de software.
- RQF-XXX: Requerimiento funcional número X.
- RQNF-XXX: Requerimiento no funcional número X.
- NA: No Aplica.

## 1.5. Referencias
- Minuta 1
- Minuta 2
- Minuta 3
- Minuta 4

## 1.6. Resumen
El documento está dividido en 4 secciones:
- En la sección (1) se enfoca en la explicación, objetivos, metas y descripción
del documento.
- En la siguiente sección (2) se buscará reflejar una descripción clara del
producto de software a desarrollar, indicando sus características,
funcionalidades, restricciones, usuarios que interactúan y posibles
evoluciones.

- En la sección (3) se describe una lista detallada y completa de los
requerimientos que debe cumplir el sistema a desarrollar cómo interfaces (de
usuario, hardware, software, comunicación) y así también los requerimientos
no funcionales.
- En la sección (4) se anexara un resumen de las funcionalidades permitidas a
los distintos perfiles de usuario que utilizaran este sistema.

# 2. Descripción general

## 2.1. Perspectiva del producto
 N/A

## 2.2. Funcionalidad del producto
El Sistema a desarrollar está enfocado a optimizar el proceso de validación de
vacunas que se realiza sobre los inscriptos a la Facultad de Medicina al inicio de cada
ciclo lectivo. Esta validación es de carácter obligatorio para los aspirantes a la facultad
y hoy en día se realiza manualmente a cargo de la Dra. Silvia González Ayala. La
validación consiste en contrastar los certificados de vacunación de cada inscripto con
las vacunas establecidas en el calendario nacional vigente, con el objetivo de validar el
régimen de vacunación.
El producto es un sistema web que permitirá registrar el cumplimiento del
calendario nacional de vacunación no solo de los inscriptos a la carrera de la Facultad
de Medicina sino también de los docentes y no docentes en la Facultad de Medicina.
Así como también generar estadísticas y reportes de estos registros.

## 2.3. Características de los usuarios
- Administrador: Personal del Dpto de Informática de la Facultad de Medicina.
(Accederá a través de usuario y contraseña)
- Coordinador: Dra a cargo de la validación de las vacunas. (Accederá a través
de usuario y contraseña)
- Visitante: Son los alumnos inscriptos a la facultad de medicina, docentes y no
docentes de la Facultad de Medicina. (accede ingresando su dni y fecha de
nacimiento)

## 2.4. Restricciones
El cliente actualmente mantiene sistemas desarrollados sobre el framework
php Symfony y al sentirse familiarizado con este entorno, necesita que el nuevo
sistema esté desarrollado bajo las mismas herramientas de desarrollo(Symfony).
El nuevo Sistema será un sistema web desarrollado sobre la Arquitectura
Cliente-Servidor siguiendo el patrón Modelo Vista Controlador (MVC).

Las librerías y tecnologías utilizadas serán:

- Symfony 2.8
- PHP 5.6.20 como lenguaje de programación.
- MySQL 5.7 como Base de Datos.
- Doctrine como mapeador de base de datos relacional a objetos.
- HTML5 como lenguaje de marcas.
- Ajax para el manejo asincrónico de contenido.
- Bootstrap 3 como template de estilos.
- Twig como administrador de plantillas.
- CSS 3 para el manejo de hojas de estilos.
- jQuery 2.2.2 como biblioteca de JavaScript.

## 2.5. Suposiciones y dependencias
Para el funcionamiento completo del sistema se requiere:
- Conexión a Internet
- Navegador Web Internet Explorer versión >= 8, o Mozilla Firefox versión >=2.0, o Google Chrome >= 2.0.
- Acrobat Reader para leer los reportes en PDF o software similar.
Se asume que los requerimientos aquí descritos no cambiaran durante el
proyecto.

Los equipos en los que se vaya a acceder al sistema deben cumplir los
requerimientos antes indicados para garantizar una ejecución correcta del sistema.

## 2.6. Evolución previsible del sistema
> Esta sección contiene información sobre futuras mejoras que quedan por fuera del proyecto actual pero que pueden ser integradas mas adelante

# 3. Requisitos específicos

## 3.1. Requisitos funcionales
 - **[RQN-001]** - [El sistema debe permitir la carga de los usuarios visitantes desde un archivo excel con los siguientes datos: Nro de ficha, nombre, apellido, fecha de nacimiento, tipo de documento, número de documento, email, fecha descripción, localidad, código postal, partido, provincia y país. En caso de existir en el sistema, este no debe ser 
 cargado. Al finalizar la carga se mostraran los usuarios visitantes no cargados (si existe alguno) y la cantidad de 
 usuarios cargados exitosa mente.]

- **[RQF-002]** - [El sistema debe permitir a un administrador dar de alta a un usuario visitante con la siguiente información: nombre, apellido, fecha de nacimiento, tipo de documento, número de documento, e-mail, fecha de inscripción, 
 localidad, código postal, partido, provincia, país, legajo (opcional), comentario (opcional). En caso de existir, este no 
 debe ser cargado y debe informar de la existencia del usuario visitante.]

- **[RQF-003]** - [El sistema debe permitir a un administrador modificar alguno de los siguientes datos de un usuario visitante: nombre, apellido, fecha de nacimiento, tipo de documento, número de documento, e-mail, fecha de inscripción, localidad, código postal, partido, provincia, país, legajo (opcional), comentario (opcional).]

- **[RQF-004]** - [El sistema debe permitir a un administrador eliminar lógicamente un usuario visitante.]

- **[RQF-005]** - [El sistema debe permitir a un administrador o coordinador ver el detalle de un visitante donde se 
 ostrarán los siguientes campos: Nro de ficha, nombre, apellido, fecha de nacimiento, tipo de documento, número de 
 documento, email, fecha de inscripción, localidad, código postal, partido, provincia, país, legajo (opcional) y comentario (opcional). También se mostrará el registro de vacunación del usuario con el comentario público asociado y también se mostrará el comentario privado para el perfil coordinador.]

- **[RQF-006]** - [El sistema debe permitir iniciar sesión con usuario y contraseña para los perfiles administrador y coordinador. Iniciar sesión con dni y fecha de nacimiento para los visitantes.]

- **[RQF-007]** - [El sistema debe permitir cerrar sesión.]

- **[RQF-008]** - [El sistema debe permitir a un administrador la adición de vacunas con los siguientes datos: nombre completo de vacuna, abreviatura, dosis requeridas, si se requiere registrar su vencimiento, si es considerada de carácter obligatorio en relación al calendario de vacunación.]

- **[RQF-009]** - [El sistema debe permitir a un administrador la modificación de vacunas de alguno de los siguientes datos: nombre completo de vacuna, abreviatura,dosis requeridas, si se requiere registrar su vencimiento, si es considerada de carácter obligatorio en relación al calendario de vacunación.]

- **[RQF-010]** - [El sistema debe permitir a un administrador o coordinador marcar una vacuna cómo perteneciente al calendario nacional de vacunación]

- **[RQF-011]** - [El sistema debe permitir a un administrador dar de baja vacunas de manera lógica.]

- **[RQF-012]** - [El sistema debe permitir a un administrador ver el listado de las vacunas existentes en el sistema. Se mostrarán el nombre completo junto con su abreviatura. Todas las vacunas se mostrarán en 1 página.]

- **[RQF-013]** - [El sistema debe permitir a un administrador o coordinador el alta de enfermedades, ingresando: nombre, abreviatura, descripción.]

- **[RQF-014]** - [El sistema debe permitir a un administrador listar las enfermedades existentes en el sistema, mostrando: nombre, abreviatura, descripción. Se mostrarán todas las enfermedades en 1 página.]

- **[RQF-015]** - [El sistema debe permitir a un administrador o coordinador modificar alguno de los siguientes datos de una enfermedad:nombre, abreviatura, descripción.]

- **[RQF-016]** - [El sistema debe permitir a un administrador o coordinador eliminar una enfermedad.]

- **[RQF-017]** - [El sistema debe permitir a un coordinador asignar una enfermedad a un usuario visitante.]

- **[RQF-018]** - [El sistema debe permitir a un coordinador o administrador asociar una enfermedad a una vacuna.]

- **[RQF-019]** - [El sistema debe permitir a un coordinador registrar el estado de vacunación de un usuario visitante mediante un formulario que permita registrar los siguientes campos de cada vacuna cargada en el sistema: dosis (en caso de
corresponder), completa/incompleta, fecha de vencimiento (en caso de corresponder) y una observación (opcional). De cada usuario debe permitir registrar si cumple o no cumple con el calendario de vacunación y asociar un comentario público y/o uno privado (opcionales).]

- **[RQF-020]** - [El sistema debe permitir a un coordinador editar el registro completado en el [RQF-018]]

- **[RQF-021]** - [El sistema debe permitir a un administrador o coordinador listar todos los usuarios visitantes en el sistema. Se mostrará paginado con 20 usuarios visitantes por página. Los datos que se mostrarán son: dni, nombre, cumple/no cumple el régimen de vacunación obligatorio. Los mismos estarán en orden alfabético ascendente
según su apellido.]

- **[RQF-022]** - [El sistema debe permitir a un administrador o coordinador filtrar los visitantes según su dni o apellido. Los datos que se mostrarán son: dni, nombre, email, cumple/no cumple.]

- **[RQF-023]** - [El sistema debe permitir a los visitantes ver el resultado actual de la validación de sus vacunas, junto con los comentarios públicos asociados a dicho resultado.]

- **[RQF-024]** - [El sistema debe mostrar al perfil visitante los resultados de la validación del régimen de vacunación dados por el médico con los siguientes datos: Listado de: nombre de vacuna y si cumple o no. Al final se mostrará la observación pública asociada.]

- **[RQF-025]** - [El sistema debe permitir a un administrador o coordinador generar un reporte con aquellos usuarios visitantes que hayan cumplido el régimen de vacunación obligatoria con los siguientes datos:número de ficha, número de documento, nombre, apellido, municipio y provincia de procedencia, fecha de vencimiento de 2 vacunas ingresadas como parámetro del reporte (Por ejemplo, “Doble Bacteriana” y “Hepatitis B”). El orden de los datos debe ser por número de ficha, y debe permitirse la opción de ordenarlos tanto por municipio como por provincia de procedencia.]

- **[RQF-026]** - [El sistema debe ofrecer la posibilidad de exportar el listado anteriormente mencionado en el requerimiento [RQF-024] a un documento en formato PDF.]

- **[RQF-027]** - [El sistema debe permitir a un administrador o coordinador la posibilidad de mostrar a través de un gráfico de barras alguno de los siguientes datos:


    - La cantidad de usuarios visitantes que cumplen con el calendario de
vacunación completo y los que tiene el calendario incompleto.

    - La cantidad de usuarios visitantes que hayan recibido una cantidad especifica
de dosis de una o mas vacunas ingresadas como parámetro (Por ejemplo, quienes
recibieron 2 dosis de la vacuna “Triple Viral”)

     - Los datos se agruparán en rangos de 5 años partiendo de los 15 años hasta 64
años y el último rango de las personas mayores a 64 años.]

- **[RQF-028]** - [El sistema debe permitir a un administrador dar de alta a un administrador con los siguientes datos: nombre de usuario y contraseña.]

- **[RQF-029]** - [El sistema debe permitir a un administrador modificar alguno de los datos descriptos en [RQF-028]]

- **[RQF-030]** - [El sistema debe permitir a un administrador dar de baja a un administrador]

- **[RQF-031]** - [El sistema debe permitir a un administrador dar de alta a un coordinador con los siguientes datos: nombre de usuario y contraseña]

- **[RQF-032]** - [El sistema debe permitir a un administrador modificar alguno de los datos descriptos en [RQF-031]]

- **[RQF-033]** - [El sistema debe permitir a un administrador dar de baja a un coordinador.]

## 3.2. Requisitos no funcionales
> Esta sección contiene el listado de los requisitos no funcionales del proyecto. Cada requisito debe estar codificado con el prefijo ```RQN-``` y un valor numérico incremental.

 - **[RQN-001]** - [Descripción del requisito no funcional]
 - **[RQN-002]** - [Descripción del requisito no funcional]
 - **[RQN-003]** - [Descripción del requisito no funcional]


