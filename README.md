# grupo4-incidencias-web
## Primeros pasos - Repositorio.
1. Los colaboradores invitados de este repositorio deben clonar este repositorio.
- Comando para clonar:
*git clone <ruta https a este repositorio>*
2. Una vez con el repositorio clonado, hay que estar en la rama "main".
3. En el caso de no estar en la rama "main", cambiad de rama.
- Comando para cambiar de brench (rama).
*git checkout main*
4. Cada uno creara su propia rama a partir de la rama main para trabajar en ella y subir sus partes.
- Comando para crear brench y cambiarte a ella (rama)
*git checkout -b <tu nombre>*

## Pasos a seguir - Trabajar sobre el proyecto.
1. Para trabajar sobre el proyecto, cuando te toque hacer tu parte, debes trabajar sobre la version que este en el main. Los cambios que hagas, luego los subes a tu rama, para ser posteriormente verificar si son  aptos para ser subidos al main.
- Comando para obtener la carpeta con el proyecto.
*git checkout main* //Cambiamos de rama
*git pull orogin main* //Obtienes la ultima verion del proyecto
*git checkout <tu nombre>* //Vuelves a tu rama
*git merge main* //Mezclas los cambios de main en tu rama
## Pasos a seguir - Subir cambios realizados sobre el proyecto.
1. Preparar cambios antes de subirlos definitivamente.
- Comando para subir los cambios al staging area.
*git add .*
2. Para subir los cambios definitivamente a tu rama.
- Comando para subir cambios al repositorio remoto y especificar el commit.
*git commit -m <Mensaje>*
*git push*
3. Para que otros puedan revisar tus cambios.
- Comando
*git pull request*
4. Rúben e Inás se encargaran ser verificar que los cambios sean aptos para subirlos al main.
