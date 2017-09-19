> Este es un párrafo de ayuda para guiar en la confección del documento de casos de uso
El documento finalizado no debería contener ninguno de los párrafos de ayuda.

# Documento de diseño - Casos de uso

## UC-001 - NOMBRE_DEL_CASO_DE_USO
> Ejemplos de nombres de casos de uso: Inicio de sesión, Modificación de accesibilidad, Recuperación de contraseña, Cierre de caja.

> Cada caso de uso debe estar codificado con el prefijo ```UC-``` y un valor numérico incremental.

### Descripción

> Descripción del caso de uso. Ejemplo:

> Este caso de uso permite al vendedor registrar un artículo en el sistema.

### Precondiciones

> Cada precondición se especifica dentro de una viñeta distinta

 - Precondición 1
 - Precondición 2
 - Precondición N

### Secuencia normal

> Secuencia normal de pasos para el caso de uso. 
La secuencia no debería tener bifurcaciones y cada paso solo debe ser una interacción del usuario con el sistema o del sistema con el usuario. 
No deberían existir dos pasos seguidos del usuario o del sistema.

> En caso que exista la necesidad de una bifurcación, muchas veces la respuesta está en realizar un nuevo caso de uso mas específico con ciertas precondiciones.

 1. Paso 1
 2. Paso 2
 3. Paso 3

### Postcondiciones
 - Postcondición 1
 - Postcondición 2
 - Postcondición N

### Excepciones

> Cada excepción está asociada a un paso de la secuencia normal (PASO_X).
> La DESCRIPCION_DE_LA_EXCEPCION es la condición que se tiene que cumplir para que se produzca dicha excepción.

> Cada excepción tiene un conjunto de pasos que se especifica de la misma manera que la secuencia normal.

> El último paso de la excepción debe especificar si el caso de uso queda sin efecto (no se cumplen las postcondiciones) o el caso de uso termina con éxito (se cumplen las postcondiciones).


#### Excepción paso PASO_X
 Si DESCRIPCIÓN_DE_LA_EXCEPCIÓN

 1. Paso excepcional 1
 2. Paso excepcional 2
 3. Paso excepcional N
 4. El caso de uso queda sin efecto | El caso de uso termina con éxito

#### Excepción paso PASO_X
 Si DESCRIPCION_DE_LA_EXCEPCION

 1. Paso 1
 2. Paso 2
 3. Paso N
 4. El caso de uso queda sin efecto | El caso de uso termina con éxito

### Observaciones

> Cualquier observación, nota o agregado al caso de uso.
