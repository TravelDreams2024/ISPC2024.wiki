<details>

<summary>COMANDOS PARA EJECUTAR EL SERVIDOR DJANGO</summary>

# COMANDOS PARA EJECUTAR EL SERVIDOR DJANGO

<p align="center">
    <img src="https://github.com/ccrrff2014/PruebasTravel/blob/9b0b7ad2ad0c46886825f9f954fe7c4a5ef2350c/NO%20BORRAR/logo.jpg" alt="Icon">
</p>

> [!NOTE]
>Este proceso sirve para trabajar con una base de datos que creó otra persona y además para  “subir la base de datos” a una simulación de servidor remoto en local host.
 
**1)  Abrir  XAMP en este orden:**

``
1ro: Apache
``

``
2do: MySQL
``        

**2) 🐬 Abrir Workbench 🐬** 

**3) 📂 Posicionarse en la Carpeta “BackEnd” Hasta que se indique lo contrario**

**4) ⭕ PARA CREAR EL ENTORNO VIRTUAL ⭕**

```powershell
python -m venv venv
```  

**5) 🟢    ACTIVAR TU ENTORNO VIRTUAL     🟢**

```powershell
.\venv\Scripts\activate
```
> [!NOTE]
>Tienen que ver el directorio con este formato:

``
(venv) PS C:\Users\ISPC2024-BackEnd\DreamTravel>      
``

**6) 📋 INSTALAR EL REQUIREMENT.TXT 📋**

Instalar los requisitos del proyecto:
Una vez que el entorno virtual esté activado, instala los paquetes listados en requirements.txt usando pip:

```powershell
pip install -r requirements.txt
```
**7) 🔎 VERIFICAR SI EL CONTENIDO DE REQUIREMENT.TXT SE INSTALO BIEN  🔎**

```powershell
pip list
```
**8) 📂 Posicionarse de aquí en adelante dentro de la carpeta BackEnd/DreamTravel**

**9) #️⃣#️⃣ Colocar contraseña del puerto de Workbench y Xamp #️⃣#️⃣**

En el archivo .env, que por convención en otros repos puede llamarse “.envexample” cargar esta información (Este paso se puede aplicar en cualquier paso de los anteriores) 

``
'USER': 'tu_user_aqui',
``

``
'PASSWORD': 'tu_pasword_aqui',
``

**10) 🐬 Workbench 🐬**

Maximizar Workbench y Verificar en cual de estos 2 casos estas (Este paso se puede aplicar en cualquier paso de los anteriores) 

**-Si es por 1ra vez:**
```powershell
create database dreamtravel;
use dreamtravel;
```
**-Si no es por 1ra vez:** 

Eliminar la base de datos dreamtravel y después recién usar los comandos anteriores (Si ya tenemos las tablas en Workbench y en Django realizamos la migración, podríamos tener errores, es por esto que la eliminamos).

**11) 🔁 MIGRACIÓN EN BASE A LOS CAMBIOS EN LAS CLASES EN MODELS.PY 🔁**

```powershell
python manage.py makemigrations
```

**12) 🔁 EJECUTAR OPERACIONES DESCRIPTAS POR EL COMANDO MAKEMIGRATIOS 🔁**

```powershell
python manage.py migrate
```
**13) 🦹‍♂️ CREAMOS EL SUPERUSER PARA PODER ENTRAR AL ADMIN de DJANGO 🦹‍♂️**

Nota: Todo este proceso, sirve para utilizar la base de datos y las tablas que otra persona creo en su computadora, con workbench, esa persona creo un super usuario pero nosotros teneos que crear otro con el siguiente comando:

```powershell
python manage.py createsuperuser
```
``
🦹‍♂️ USUARIO: 
``
``
Nombre del Super Usuario
``

``
🔑 CONTRASEÑA:
``
``
#######
``

**14) 🚀 CORRER EL SERVIDOR DJANGO 🚀**

```powershell
python manage.py runserver
```

**15) 🛑  Cuando terminamos de trabajar con Django, debemos detener Django y el entorno Virtual  🛑**

🛑  Para detener el Servidor Django  🛑:  Nos posicionamos en la consola en la que usamos el comando para ejecutarlo, hacemos clic como para escribir algo, y presionamos:

``Ctrl`` + ``C``

🛑  Para Desactivar el entorno Virtual, en este caso “venv”  🛑: 

```powershell
deactivate
```

ejemplo:                                                                     
``
(venv) PS C:\Users\ISPC2024-BackEnd\DreamTravel> deactivate
``

</details>