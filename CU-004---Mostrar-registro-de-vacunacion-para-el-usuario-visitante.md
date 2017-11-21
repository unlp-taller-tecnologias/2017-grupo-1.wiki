### CU-004 - Mostrar registro de vacunacion para el usuario visitante

## Descripcíon

Este caso de uso permite mostrar en pantalla el registro de vacunacion de un usuario visitante junto con el ultimo comentario publico asociado (Y privado en caso de verlo el mismo usuario visitante)

## Precondiciones

* El usuario visitante se encuentra logueado
* El usuario visitante posee un registro de vacunacion asociado

## Secuencia normal

1. El usuario selecciona la opcion "Ver registro de vacunacion"
2. El sistema muestra todas las vacunas asociadas, junto con las dosis recibidas y si cumple la misma, si cumple el registro de vacunacion obligatorio y el ultimo comentario publico asociado, junto con su fecha y el usuario coordinador que lo creo

## Postcondicion

* El usaurio visitante mira su registro de vacunacion y los comentarios asociados

## Excepciones

## Excepcion para el PASO 2

Si el usuario visitante no posee un registro de vacunacion

1. El sistema informa de esta situacion
2. Este caso de uso queda anulado

## Observaciones

NA