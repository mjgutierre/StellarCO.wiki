# ¿Qué es un guía de programación y cuál es su objetivo?

Es un conjunto de pautas y normas que nuestro equipo de StellarCO sigue al escribir código fuente en el lenguaje de programación php. Estas reglas tienen como objetivo establecer un conjunto de prácticas comunes que hacen que el código sea más legible, mantenible y consistente. Para esto utilizaremos una herramienta de estilo de código PHP del Framework Laravel llamado `Laravel Pint`.  

Para más información de click [aquí](https://github.com/laravel/pint)

# ¿Cuándo se utilizara?

Esta guía de programación se utilizara **antes de subir un commit** al repositorio. 

# Especificaciones Técnicas

1. Diríjase a la carpeta raíz del proyecto 

       cd StellarCO

1. Ejecute el siguiente comando 

       ./vendor/bin/pint

1. Si se quiere aplicar a un archivo en especifico se puede ejecutar 

       ./vendor/bin/pint app/Models
 
       ./vendor/bin/pint app/Models/User.php