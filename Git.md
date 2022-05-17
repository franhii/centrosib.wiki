**# GUIA DE GIT**

1) Descargar git -> https://git-scm.com/downloads

![image](https://user-images.githubusercontent.com/77375609/168858493-fef1f1ee-30c8-45a5-8725-c8cb39be33d2.png)

![image](https://user-images.githubusercontent.com/77375609/168858671-0da81969-2371-472f-aea5-628b13d57d64.png)

O link directo -> https://github.com/git-for-windows/git/releases/download/v2.36.1.windows.1/Git-2.36.1-64-bit.exe

2) Una vez descargado instalar (Abren el exe, click en install y listo).
3) Una vez instalado crean una carpeta en el escritorio y la abren (Ej: yo creé la carpeta programacion 2).

![image](https://user-images.githubusercontent.com/77375609/168859077-4b3728fa-6942-452e-839d-c6bdda30b40e.png)

4)Dentro de esa carpeta, click derecho -> Git Bash Here.

![image](https://user-images.githubusercontent.com/77375609/168859197-1f4c48c0-8b96-41c4-8c3e-f75b79659fd8.png)

5) Hacer el GIT CLONE del repositorio este. -> https://github.com/franhii/centrosib.git
comando es -> GIT CLONE https://github.com/franhii/centrosib.git
SI TODO SALIO BIEN COMO EN LA IMAGEN TENDRIAN LA CARPETA "centrosib"

![image](https://user-images.githubusercontent.com/77375609/168859519-16770ef7-3de4-4a27-97bf-feaea53d0038.png)

6) Entrar a la carpeta de centrosib y hacen lo mismo inician con click derecho git bash here veran que dicen que estan en la rama MAIN (principal)

![image](https://user-images.githubusercontent.com/77375609/168859989-f367cb83-136b-4af5-aaa1-62877ce069da.png)

7) Van a crear SUS ramas donde tienen que trabajar, para esto necesitamos hacer un git branch (tu nombre). Ej: GIT BRANCH francis

![image](https://user-images.githubusercontent.com/77375609/168860264-32f280c5-c22a-464d-bcc6-071c3cf25dcd.png)

8) Ahora chequeen que exista su rama con GIT BRANCH, si no pones nada te va a mostrar las ramas disponibles ej:

![image](https://user-images.githubusercontent.com/77375609/168860468-e8a8fa5d-6d0c-4c9c-983b-ee9fc2d47707.png)

el * indica donde estás ahora, digamos ahi seguimos en Main pero tu rama se creo, lo que haremos es movernos de la rama main a la rama (tu nombre)
con el comando GIT CHECKOUT (tu nombre), se verifica que en la consola diga en vez de MAIN, DIRIA (TU NOMBRE).

![image](https://user-images.githubusercontent.com/77375609/168860900-2f657c43-eaca-4f20-854c-ef70a9faba44.png)

9) Ahora una vez que estas en tu rama vas a cargarla con el proyecto, porque en este momento la creaste pero esta VACIA, con el comando
GIT PUSH ORIGIN MAIN
UOOOPA QUE PASO ME PIDE USUARIO Y TODA UNA MIERDA? PONES TU USUARIO DE GITHUB

![image](https://user-images.githubusercontent.com/77375609/168861985-e30f848d-f0e0-4fdc-8ee3-173ca7ff23ea.png)

TE VA A PEDIR UNA PASSWORD Y NO ES LA PASSWORD 
PASO 9-1) En GITHUB EN EL LOGO DE TU PERFIL A LA DERECHA(UNA VEZ QUE ESTAS LOGEADO, OBVIAMENTE) CLICK e ingresar a SETTINGS

![image](https://user-images.githubusercontent.com/77375609/168862802-14b5891a-00ae-452d-bc85-3a5a21ae3acb.png)

PASO 9-2) EN LA IZQUIERDA EN EL PANEL IR A FINAL DONDE DICE DEVELOPER SETTINGS

![image](https://user-images.githubusercontent.com/77375609/168863126-715bfa0c-f90a-42fe-a678-7d924e4f7a1d.png)

UNA VEZ DENTRO DE DEVELOPER SETTINGS TOCAR CLICK EN PERSONAL ACCESS TOKENS Y EN GENERATE NEW TOKEN.

![image](https://user-images.githubusercontent.com/77375609/168863348-582ae158-c3a3-46ad-a111-e4df6b084db9.png)

PASO 9-3) EN NOTE PONGAN PROGRAMACION 2, EN EXPIRATION PONGAN NO EXPIRATION

![image](https://user-images.githubusercontent.com/77375609/168863837-ef9f52e8-1649-43b6-b039-46824556e7c2.png)

PASO 9-4) TILDAR TODAS LAS OPCIONES

![image](https://user-images.githubusercontent.com/77375609/168869255-72867c04-2e81-42a3-92b7-4bedaee9c04f.png)

PASO 9-5) POR ULTIMO EN GENERATE TOKEN Y EL TOKEN SE GENERA.

![image](https://user-images.githubusercontent.com/77375609/168869338-ffab8238-ffec-4594-89c4-9f498ba29c86.png)

PASO 9-6) COPIAMOS EL TOKEN QUE NOS GENERO

![image](https://user-images.githubusercontent.com/77375609/168864299-4e97465c-7eaa-4c72-90e5-91fb4957f6d8.png)

PASO 9-7) LO PEGAMOS EN LA VENTANA DONDE NOS PIDE LA PASSWORD LE DAS A OK, SI TODO SALIO BIEN TENDRÍA QUE APARECERNOS ASÍ.

![image](https://user-images.githubusercontent.com/77375609/168869467-cc579b63-b958-4fe5-ae8d-b7b9820bd406.png)

PASO 9-8) CERRAMOS LA CONSOLA Y CADA VEZ QUE QUERRAMOS USARLA PARA SUBIR LOS ARCHIVOS QUE MODIFICAMOS A GITHUB TIENEN QUE HACER CLICK DERECHO DENTRO DE LA CARPETA CENTROSIB Y GIT BASH HERE.
10) HEMOS COMPLETADO LA CONEXIÓN DE GIT A GITHUB Y APRENDIMOS GIT CLONE, GIT BRANCH, GIT BRANCH TUNOMBRE(CREAR RAMA),GIT CHECKOUT RAMA (PARA MOVERSE EN LAS RAMAS) Y GIT PUSH ORIGIN (RAMA) PARA SUBIR LOS ARCHIVOS A TU RAMA. 
------------------------------------
AHORA VAMOS A COMO SUBIR ARCHIVOS.
1)DENTRO DE LA CARPETA CENTROSIB CREAMOS UN ARCHIVO .TXT (BLOC DE NOTAS) Y LE PONEMOS ASDJASHFAS ADENTRO Y LO GUARDAMOS.
2) INICIAMOS EL GIT BASH HERE EN LA CARPETA CENTROSIB Y NOS FIJEMOS QUE ESTEMOS PRIMERO EN NUESTRA RAMA, DESPUES HACEMOS UN
GIT STATUS

![image](https://user-images.githubusercontent.com/77375609/168870785-7cb6805b-8712-45be-a0ba-8afe18f40f00.png)

VERAN EN ROJO APARECERA LO QUE ELIMINAMOS Y MODIFICAMOS (LOS CAMBIOS QUE NO ESTAN SUBIDOS EN SU RAMA DE GIT.)
PARA AGREGAR LOS ARCHIVOS A SUBIR UTILIZAREMOS
GIT ADD .

![image](https://user-images.githubusercontent.com/77375609/168871002-5aabef45-c3de-41b5-9102-5814b60e371c.png)

DESPUES CHEKEAMOS QUE SE HAYA AGREGADO LOS O EL ARCHIVO QUE MODIFICAMOS A SU RAMA, APARECERA EN VERDE.
GIT STATUS

![image](https://user-images.githubusercontent.com/77375609/168871118-92c21100-fae5-4709-8675-36f4f8f918fa.png)

UNA VEZ QUE VEMOS QUE YA ESTAN CARGADOS LOS ARCHIVOS A SUBIR, TENEMOS QUE HACER UN COMMIT, SERÍA UNA DECLARACIÓN DONDE PONEMOS QUE ESTAMOS SUBIENDO
EL COMANDO ES
GIT COMMIT -M "aca pones lo que subis, ej: estoy subiendo el txt de prueba"

![image](https://user-images.githubusercontent.com/77375609/168871432-d5e449d7-b2dd-4d31-b9b0-a7fcc48d23f4.png)

UNA VEZ COMMIT YA PODEMOS SUBIRLO A NUESTRA RAMA, CON EL COMANDO NUEVAMENTE
GIT PUSH ORIGIN (MI RAMA). SI TODO SALIÓ BIEN PODEMOS VER LOS NUEVOS ARCHIVOS EN LA PAG DE GITHUB EN NUESTRA RAMA.

![image](https://user-images.githubusercontent.com/77375609/168872031-f0e87cdd-6e5f-407e-8f98-47a38ecc8a5b.png)

MIRAMOS Y LISTO.

![image](https://user-images.githubusercontent.com/77375609/168872449-0932832d-d324-4f35-adb1-eb024b8ae8b9.png)







