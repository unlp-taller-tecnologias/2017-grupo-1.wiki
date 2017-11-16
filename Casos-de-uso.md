## UC-001 - Registro de vacunación

### Descripción

Este caso de uso permite mostrar en pantalla la información completa de las vacunas posibles que un usuario visitante puede tener aplicadas, permitiendo completar el formulario con los datos del usuario visitante y posteriormente almacenar ésta informaciòn en el Sistema

### Precondiciones

* El usuario coordinador se encuentra logueado en el Sistema
* Se identificó y seleccionó un usuario visitante existe en el sistema
* El usuario visitante no posee un registro de vacunación precargado en el Sistema.

### Secuencia normal

1. El sistema muestra todas las vacunas conocidas por el Sistema hasta el momento con los campos vacíos para ser completados por el usuario coordinador. La lista se encuentra agrupada por vacunas obligatorias y opcionales.
2. El actor coordinador completa el formulario de cada vacuna ingresando dosis recibidas (en caso de corresponder), fecha de vencimiento (en caso de corresponder) y selecciona completa/incompleta para cada una con un comentario opcional.
3. El actor coordinador selecciona si el usuario visitante cumple o no con el calendario nacional de vacunación e ingresa un comentario público y/o privado opcional
4. El sistema informa que los datos se guardaron exitosamente.

### Postcondiciones

* Se guardó el registro completo de vacunación de un usuario visitante en el Sistema.
* Para cada registro de vacuna con estado “completa”, se actualiza la fecha de modificación a la actual del Sistema.

### Excepciones

#### Excepción para PASO 3
 Si a una vacuna se la marcó como completa y no se indicó la fecha de vencimiento (En caso de ser obligatoria)

1.El sistema informa del error
2.El caso de uso queda sin efecto y debe reiniciarse en el paso 2.

### Observaciones

NA



## UC-002 - Modificar registro de vacunación

### Descripción

Este caso de uso permite mostrar el registro completo de vacunación de un usuario visitante, permitiendo la modificación de alguno/s de sus datos por parte del usuario coordinador.

###Precondiciones

* El usuario coordinador se encuentra logueado en el Sistema
* Se identificó y seleccionó un usuario visitante existe en el sistema
* El usuario visitante posee un registro de vacunación precargado en el Sistema.

### Secuencia normal

1. El sistema muestra todas las vacunas con los datos registrados de cada una de ellas, también mostrará las nuevas vacunas cargadas en el sistema si existiesen y precargadas como “incompleta”
2. El actor coordinador modifica y/o completa información de la/s vacuna/s.
3. El sistema informa que los datos se guardaron exitosamente.


### Postcondiciones

* Se modifica la fecha de la última modificación del registro.
* Se actualizó el registro completo de vacunación de un usuario visitante determinado.

##Excepciones

#Excepcion para PASO 3

Si una vacuna se la marcó como completa y no se indicó su fecha de vencimiento (Si fuera obligatorio)

1. El sistema muestra un error informando de la situacion.
2. El caso de uso queda sin efecto y debe reiniciarse

### UC-003 - Agregar comentario Público/Privado

### Descripcion

Este caso de uso permite agregar un comentario Público y/o Privado a un registro de vacunacion 

### Precondiciones

* El usuario coordinador se encuentra logueado en el Sistema
* Se identificó y seleccionó un usuario visitante existe en el sistema
* El usuario visitante posee un registro de vacunación precargado en el Sistema.

## Secuencia normal

1. El usuario coordinador ingresa un comentario publico y/o privado
2. El sistema informa que el/los comentario/s han sido guardados exitosamente

## Postcondiciones

* El registro de vacunacion posee un comentario publico y/o privado asociado

## Excepciones

NA

## Observaciones

NA

### CU-004 - Mostrar registro de vacunacion

## Descripcíon

Este caso de uso, m