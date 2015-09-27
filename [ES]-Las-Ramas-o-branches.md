# Ramas del proyecto

Una rama es una copia de código independiente de otra. Voxel utiliza 5 ramas principales las cuales sirven para llevar el control del código y las versiones.

## Las Ramas

Todo el trabajo se hará en la rama **develop**, es la que mas cambia, en esta se llevara a cabo el desarrollo de Voxel. Si se quieren colocar ciertas características a Voxel se debe usar otra rama llamada de esta manera: **feature-"nombre"**. Por ejemplo: **feature-occlusion-culling**. A su vez este tipo de ramas se dividen en 2, las que son para versiones que están por salir y para versiones mas futuras. Cuando el desarrollo de una característica se completa, se funciona con la rama **develop**.

Ahora hablare de la rama **release**, esta rama se divide en 2 **unstable** y **stable**. Cuando el código de **develop** ya tiene las suficientes cosas para poderse convertir en una versión final, este se mueve a la rama **release-unstable** donde se llevara a cabo la revisión y corrección de errores. Cuando esta rama ya ha corregido la mayoría de problemas se mueve a la rama **release-stable** en la cual se harán comprobaciones de estabilidad y correcciones menores. Cuando ya esta lista la versión final se realizan los últimos cambios, se compila y se manda a la rama **master**, la cual contiene solo versiones finales.

Toda corrección hecha en las ramas **release** se regresara a la **develop**. Durante el proceso de corrección y revisión en las ramas **release** la rama **develop** no recibirá cambios a excepciona de correcciones.

En caso de encontrarse un bug grave en la rama **master**, esta se mueve a la rama **hotfixes**, donde se arregla y comprueba, después de esto la corrección se mueve a la rama **develop** y de regreso a **master** como una sub-versión.

## Una imagen de ejemplo
![Ejemplo](http://i.imgur.com/t1ey6GR.png)