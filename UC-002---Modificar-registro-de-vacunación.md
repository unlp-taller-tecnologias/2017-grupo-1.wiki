
## UC-002 - Modificar registro de vacunación

### Descripción

Este caso de uso permite mostrar el registro completo de vacunación de un usuario visitante, permitiendo la modificación de alguno/s de sus datos por parte del usuario coordinador.

### Precondiciones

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

## Excepciones

# Excepcion para PASO 3

Si una vacuna se la marcó como completa y no se indicó su fecha de vencimiento (Si fuera obligatorio)

1. El sistema muestra un error informando de la situacion.
2. El caso de uso queda sin efecto y debe reiniciarse

## Observaciones

NA