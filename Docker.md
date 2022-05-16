# Docker
## Prerequisitos
### WSL 2
1. Ejecutar en Powershell el comando
```
    wsl --install
```
2. Probablemente necesites reiniciar después de ese comando y seguir unas instrucciones.
## Instalación: 
### [Descarga](https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe)

1. Doble click en el archivo Docker Desktop Installer.exe.
2. Asegurarse de seleccionar Use WSL2 en lugar de Hyper-V en la página de Configuration. Si tú sistema solamente soporta de una de las dos solamente va a parecer esa opción.
3. Seguí las instrucciones del instalador.
4. Cuando termine la instalación apretar en Close para finalizar con la instalación.

## Iniciar Docker Desktop
1.Docker no se abre sólo así que hay que abrirla.   

![image](https://user-images.githubusercontent.com/67925799/168534543-d9a5c8b3-9e2a-4d48-9c35-0cc14e058b6d.png)   

2. Acepta con los términos de condiciones etc.
3. Ir al engranaje de configuración    

![image](https://user-images.githubusercontent.com/67925799/168536475-ab7ffaac-ac93-4f57-9baf-14e2f1860350.png)
    
4. Asegurarse qué "Use the WSL2 base engine" esté activado.    

![image](https://user-images.githubusercontent.com/67925799/168536870-1fa7e5b3-3ad1-4b81-98dc-d7c7d671e6cc.png)    

5. Asegurarse su distro de Linux esté activado tal cómo está la imagen ( La version de Ubuntu que tengan puede ser diferente a la mía )

![image](https://user-images.githubusercontent.com/67925799/168537136-600109be-a2a2-4cce-a067-b06f0f239c3a.png)
    
## Cómo utilizarlo

1. Ir a la carpeta donde tienen descargado el repositorio.
2. Click derecho y abran con PowerShell o cualquier terminal que les aparezca.    

![image](https://user-images.githubusercontent.com/67925799/168537574-b2fe946e-580d-472c-ab21-48948a3149e3.png)
    
3. Ejecutar dentro de la consola el comando 
```
docker-compose up --build 
  (Una vez que compramos como funciona luego se le va a agregar el parámetro -d)
docker-compose up --build -d)
```
#### Ejemplo de lo que debería devolver
![image](https://user-images.githubusercontent.com/67925799/168537995-a6a01c92-f80c-44c1-bfd5-6ad6ceecb1d2.png)
    
4. Y por ultimo para comprobar abrimos el navegar y vamos a la dirección [http:localhost:3000/](http:localhost:3000/) y tenemos que ver esto.    
![image](https://user-images.githubusercontent.com/67925799/168542233-029c1e95-8353-46f3-95b6-0f36550a0c4c.png)
   
# Listo pa 👍 
