
Reglas esenciales de programación para StellarCO en Laravel. 

* Reglas para controladores 
1. No se hacen validaciones 
1. Se deben tener en cada método el tipo de retorno
1. Se deben tener en cada método el tipo de dato

* Reglas para modelos
1. Las validaciones de los datos se hacen en los modelos
1. Se deben tener el comentario con la definición de los atributos del modelo junto a su tipo de dato 

* Reglas para vistas

1. Toda vista debe extender del layout app
1. Todas las vistas deben ser Blade
1. No se abre y cierra php dentro de las vistas
1. Se debe trabajar con la misma paleta de colores y garantizar consistencia visual en toda la app

* Reglas para rutas
1. Toda ruta debe estar asociada a un controlador.
1. Nombrar las rutas de igual manera **ej-> product.index, product.show**