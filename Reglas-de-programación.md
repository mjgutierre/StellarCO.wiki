
### Reglas esenciales de programación para StellarCO en Laravel. 

Las reglas de programación de StellarCO tienen como objetivo establecer un conjunto de prácticas comunes que hacen que el código sea más legible, mantenible, consistente y que nos ayuden reducir errores así como facilitar la lectura de nuestro proyecto.
Al seguir reglas de programación, los desarrolladores de nuestro equipo pueden escribir código de alta calidad que sea más fácil de mantener y comprender, lo que en última instancia contribuye al éxito de StellarCO.

### Reglas para las diferentes carpetas de nuestro StellarCO

* Reglas para controladores 
1. No se hacen validaciones de tipo request
1. Se deben tener en cada método el tipo de retorno
1. Se deben tener en cada método el tipo de cada argumento 

* Reglas para modelos
1. Las validaciones de los datos se hacen en los modelos
1. Se deben tener el comentario con la definición de los atributos del modelo junto a su tipo de dato 
1. Cada atributo debe tener sus respectivos getters y setters
1. En cada modelo deben estar los respectivos relaciones.
1. No se hacen validaciones de tipo request
1. Se deben tener en cada método el tipo de retorno
1. Se deben tener en cada método el tipo de cada argumento 

* Reglas para vistas
1. Toda vista de USUARIO FINAL debe extender del layout app
1. Toda vista de ADMIN debe extender del layout admin
1. Todas las vistas deben ser Blade
1. No se abre y cierra php dentro de las vistas
1. Se debe trabajar con la misma paleta de colores y garantizar consistencia visual en toda la app

* Reglas para rutas
1. Toda ruta debe estar asociada a un controlador.
1. Nombrar las rutas de igual manera **ej-> product.index, product.show**