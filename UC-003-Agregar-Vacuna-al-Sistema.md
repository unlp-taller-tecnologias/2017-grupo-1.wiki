## UC 003 Agregar Vacuna al Sistema

### Descripción

El Sistema muestra el formulario de carga para una nueva vacuna y se procede a persistir el nuevo registro en el SIstema.

### Precondiciones

* El usuario administrador se encuentra logueado en el Sistema

### Secuencia normal

1. El sistema muestra el formulario para completar con los campos que componen una vacuna: nombre completo de vacuna, abreviatura, dosis requeridas, vencimiento de la dosis y si pertenece al calendario obligatorio o es optativa.
2. El usuario administrador completa los datos requeridos
3. El usuario selecciona la opción de guardar  la nueva vacuna cargada.
4. El sistema informa que los datos se guardaron exitosamente.



### Postcondiciones

* Se agregó una nueva vacuna en el Sistema

## Excepciones

# Excepcion para PASO 3

3.   El sistema muestra un error si a una vacuna ya se encuentra cargada en el sistema con el mismo nombre completo y/o abreviado. No se guarda la vacuna en el sistema


## Observaciones

NA