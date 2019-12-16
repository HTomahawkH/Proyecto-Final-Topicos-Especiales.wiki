### Realización del Programa

1.	Instalamos PYTHON utilizando el siguiente link https://www.python.org/downloads/ Es de SUMA importancia instalarlo en un lugar que recordemos para los siguientes pasos. Ejemplo en un lugar específico del disco C.

2.	Es decisión personal que IDE utilizar para programar en PYTHON muchos utilizan Anaconda y otros Pycharm. Para este pequeño tutorial utilizare Pycharm por su sencillez y fácil instalación.


3.	Descargamos Pycharm https://www.jetbrains.com/pycharm/download/

4.	Descargamos QtDesigner la versión sencilla https://build-system.fman.io/qt-designer-download


5.	Podemos crear un folder donde guardaremos nuestros files de qtdesigner y nuestros .py.

6.	Abrimos qtdesigner y le damos a file new y podemos escoger Windows o widget (yo utilice widget) realizamos nuestro front end y los vamos salvando. Cada form debe ser salvado de manera independiente y al revisar el folder donde los estamos grabando podemos ver que son archivos .ui (en internet decía que también se les puede decir archivos tipo .xml)


7.	Una vez que tenemos nuestros ui listos procedemos transformarlos archivos .py. Esto se hace utilizando PYQT5. https://pypi.org/project/PyQt5/ . Si no saben como instalar de esta manera les doy un par de datos si se van a la carpeta donde tienen instalado el Python puden entrar y hacer SHIFT + Click derecho y escoger la opción Open powershell window here y luego intresar el comando pip install PyQt5 o pip3 install PyQt5 el que funcione.









8.	Al terminar este paso deben tener adentro de la carpeta de Scripts los siguientes dos archivos: pyrcc5 y pyuic5.

 

9.	Ahora estamos listos para ingresar a Pycharm. Si no realizamos los siguientes pasos tendríamos que cada vez que hacemos un cambio en nuestro ui correr el comando de manera manual. En los siguientes pasos automatizaremos este proceso como se ve en el video: https://www.youtube.com/watch?v=8jI_B0Dnu4E

10.	Debe quedar así:  
 Name: PyUic  
 Program: D:\python3.8\Scripts\pyuic5.exe  
 Arguments: $FileName$ -o $FileNameWithoutExtension$.py -x  
Working directory: $FileDir$

 




11.	Es importante recalcar que se debe agregar -x para que el file creado sea un Ejecutable que contenga un __main__

12.	Ahora como muestra el video podemos agregar seleccionar cualquier file .ui en pycharm darle click derecho tools seleccionar nuestra tool y nos generara un archivo .py ejecutable.

13.	IMPORTANTE: Se puede programar en el .py creado pero si por accidente o deliberadamente se vuelve a generar el .py se perderá toda programación que no sea del archivo .ui original. Por esto es importante generar copias de lo que uno va programando.
