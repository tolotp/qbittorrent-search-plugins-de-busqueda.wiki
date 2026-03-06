Una vez instalado el plugin de lat-team, se va a crear un archivo .ini en tu carpeta personal `C:\Usuarios\TuNombreDeUsuario` en Windows, o `/home/TuUsuario` en Linux.

**⚠️IMPORTANTE: Antes de buscar algo tienes que hacer este proceso sino no te va a funcionar el plugin a la hora de buscar cosas ya que necesitas iniciar sesión.**

Esta guía va a estar hecha para Windows, para ir a nuestra carpeta de usuario hay varias opciones:

1. Aplastar las teclas windows + r se abrirá una ventana llamada ejecutar, en esa pestaña pones un . solo eso, y le damos a enter y nos mandara a nuestra carpeta de usuario.

2. Buscamos en el buscador de windows la palabra "ejecutar" le damos click a ese programa y se abrirá una ventana llamada ejecutar, en esa pestaña pones un . solo eso, y le damos a enter y nos mandara a nuestra carpeta de usuario.

3. Vas a tu `Disco local (C:)` > `Usuarios` > `Abres la carpeta con tu nombre de usuario`

Este es el archivo que tienes que buscar:

<img width="296" height="70" alt="image" src="https://github.com/user-attachments/assets/4fcc0e40-54d4-434c-9cc0-1b4f56a7c582" />

le das doble click y se abrirá en el bloc de notas:

<img width="433" height="195" alt="image" src="https://github.com/user-attachments/assets/0ac796be-82e2-45b1-9948-dc08f1ae4a1d" />

**Ahora este es un paso importante ¿Por qué tienes que poner tu cookie? Pues esto te servirá para iniciar sesión con tu cuenta, este método se utiliza porque si tienes 2AF o autentificación de 2 factores en tu cuenta no vas a poder iniciar sesión si te pongo un archivo para que digites solo tu `Usuario` y `contraseña`**

**¿Cómo puedo ver mi cookie? Para hacerlo tienes que seguir unos pasos:**
1. Entra a lat-team.com desde tu navegador web habitual e inicia sesión normalmente (pasando tu 2FA).

2. Una vez dentro de la página, presiona la tecla F12 en tu teclado para abrir las Herramientas de Desarrollador.

3. Ve a la pestaña Red (o Network).

4. Presiona F5 para recargar la página. Verás que empiezan a aparecer muchos elementos en la lista.

5. Haz solo 1 clic en el primer elemento de la lista (suele llamarse lat-team.com).

6. A la derecha, en la parte de "Headers" scrollea para abajo y busca la sección que esta casi por el ultimo que contenga solo la palabra `Cookie` no Set-Cookie no te confundas, solo la palabra **Cookie** que empiece con un texto al lado con `laravel_session=`

7. Verás un texto larguísimo. Copia todo ese texto larguísimo.

8. Eso lo pegas en tu archivo config.ini

Ejemplo de como debería quedar:

<img width="1202" height="148" alt="image" src="https://github.com/user-attachments/assets/ee5560d8-c0c6-44bb-8aeb-ffa44d95a7e9" />

_Nota: Censuro mi cookie porque es algo muy importante que no debe compartirse_.

Eso lo guardas y cierras el editor de texto, ahora vas a qBittorrent y seleccionas el plugin de lat-team y buscas algo para probar.

<img width="1050" height="594" alt="image" src="https://github.com/user-attachments/assets/8ba640ef-fb69-4673-b313-4003584e9fed" />

si todo va bien te deberían salir los resultados de la búsqueda.

**⚠️COSAS IMPORTANTES⚠️**
* NO COMPARTAS NUNCA TU COOKIE YA QUE ES EL ACCESO A TU CUENTA.
* LOS DATOS DE TU COOKIE SE QUEDAN GUARDADOS EN TU PC, ESTO ES PARA MAXIMIZAR LA SEGURIDAD, NADIE MAS QUE TÚ TIENES EL ACCESO A TU COOKIE Y A TU ARCHIVO .ini DONDE PUSISTE TU COOKIE.

**🚨OTROS DATOS A TENER EN CUENTA**
* Ten en cuenta que estas en un tracker privado y lo que descargues por medio del plugin en qbittorrent va a ir directamente a tus datos bajados(leech) y a tu ratio, si quieres descargar algo por medio de freeleech te recomiendo que entres a la pagina del torrent.
* Tambien te recomiendo que instales el plugin por medio de `enlace web` para que solo le des al botón de `Buscar actualizaciones` por si el plugin falla por si hay cambios en la web y de este modo se arregle solo actualizándolo o también por si se le añaden mejoras al plugin.
* Por limitaciones del mismo qBittorrent no puedo poner algunas de las categorias del tracker ya que las categorias que ves en el plugin son las que qbittorrent deja poner.