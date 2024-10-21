# Instalación, configuración del entorno de trabajo (instalación de Java/Netbeans, Python/Sublimetext)

### Instalación de Java 
* Descargamos java desde la siguiente url (en mi caso descargare para el sistema operativo linux)

[Descargar java](https://www.oracle.com/java/technologies/downloads/)

![image](https://github.com/user-attachments/assets/807410e3-00b0-4aa5-8902-3c897b4de0d3)


* Por medio de una terminal dos dirigimos a la carpeta en donde se nos descargo nuestro archivo y lo descomprimimos 

![image](https://github.com/user-attachments/assets/4c6b73f0-a6bd-4a09-9061-37e526c6fec1)

* Creamos la carpeta jvm en donde guardaremos el archivo que obtuvimos al descomprimir 

`sudo mkdir /usr/lib/jvm`

![image](https://github.com/user-attachments/assets/311c3936-b473-4dba-8ea0-f65318defbb2)

* Movemos el archivo obtenido a la carpeta que creamos anteriormente 

`sudo mv jdk-21.0.5/ /usr/lib/jvm/`

![image](https://github.com/user-attachments/assets/0f2a2fc9-9e7f-4c5b-95b4-005aaea4d538)

* Abrimos las variables de entorno y agregamos la dirección del archivo que descomprimimos y poateriormente guardamos (ctrl + o) y cerramos (ctrl + x)

`sudo nano /etc/environment`

![image](https://github.com/user-attachments/assets/fff3498f-7820-42b2-a6c0-8a5cf546244f)

`/usr/lib/jvm/jdk-21.0.5/bin"`

`JAVA_HOME="/usr/lib/jvm/jdk-21.0.5/`

![image](https://github.com/user-attachments/assets/b5742c06-7cee-4557-940c-b5786efbb9f7)

* En el caso de tener mas versiones de java ponemos los siguientes comandos para indicar que queremos trabajar con la versión de java que acabamos de descargar 

`sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk-21.0.5/bin/java" 0`

`sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk-21.0.5/bin/javac" 0`

`sudo update-alternatives --set java /usr/lib/jvm/jdk-21.0.5/bin/java`

`sudo update-alternatives --set javac /usr/lib/jvm/jdk-21.0.5/bin/javac`

![image](https://github.com/user-attachments/assets/79c5293b-4605-4b58-a886-184383c1d02e)

* Finalmente comprobamos si la instalación de java se realizo con éxito
 
![image](https://github.com/user-attachments/assets/52d7c402-64a3-494a-ad01-45cc022ee73c)


### Instalación de Netbeans

* Descargamos netbeans de el siguiente enlace, en mi caso descargare para linux 

[Descarga NetBeans](https://netbeans.apache.org/front/main/download/)


![image](https://github.com/user-attachments/assets/e2be92cf-3ff0-4672-bed6-3bdd8a35b4af)


* Por medio de la terminal nos dirigimos a la carpeta donde se descargo netbeans

![image](https://github.com/user-attachments/assets/c34a7a36-dc26-496e-99ed-ee89f0718663)


* Colocamos el siguiente comando para iniciar la instalación

`dpkg -i apache-netbeans_23-1_all.deb`

![image](https://github.com/user-attachments/assets/0903705f-1564-478e-ad6b-be18b918a9f0)

* Abrimos netBeans y comprobamos si se nos instalo correctamente 

![image](https://github.com/user-attachments/assets/24c01efd-d45d-475e-ac48-5656607d6615)

###  Crear un proyecto en Netbeans 

* Nos dirigimos a `New Project`

![image](https://github.com/user-attachments/assets/f31f4877-836e-4349-bd13-203a5d319f91)


* Seleccionamos `java with and` ->`java application`

![image](https://github.com/user-attachments/assets/61c73389-7db3-4261-b933-1cd041dc9660)

* Le damos un nombre para el proyecto y despues finish

![image](https://github.com/user-attachments/assets/38522157-8da1-4cf2-8867-5a07465e9691)

* Al crearse correctamente nos debe salir lo siguiente 

![image](https://github.com/user-attachments/assets/26921d64-c1eb-43c6-8883-af60c35100fc)


### Instalacion de python

* Comprobamos si tenemos instalado python en nuestra maquina 

`python3 --version`

![image](https://github.com/user-attachments/assets/6369126c-8bdb-4747-bb9d-c9a9e0736348)

* En caso que no tengamos instalado ejecutamos el siguiente comando y se nos instalara correctamente 

`sudo apt-get install python3.12`


### Instalacion de Sublimetext

* Descargamos sublimetext de el siguiente enlace, en mi caso descargare para linux 

[sublimetext](https://www.sublimetext.com/3)

![image](https://github.com/user-attachments/assets/d4e07395-e792-4dfe-a483-4d11192e9a0e)

* Por medio de la terminal instalamos el archivo descargado 

`sudo apt install ./sublime-text_build-3211_amd64.deb`

![image](https://github.com/user-attachments/assets/b0eb2f43-851f-431d-b1b5-8ef36ef75fbc)

* Finalmente abrimos Sublimetext para verificar si la instalacion fue realizada con exito 

![image](https://github.com/user-attachments/assets/c08bee8c-fe8f-42be-83c8-c3cba7c68d40)





