### Tópicos	Especiales	I
### Facultad	de	Ingeniería	de	Sistemas	Computacionales	
### Grupo	VIL-341
### 2do	Semestre	2019	

Proyecto	Final	(100	puntos)  
Asignada:	2 de	diciembre de	2019  
Fecha	de	Entrega:	19 de diciembre de	2019 (11:59	pm)  

Nota:	El	documento	del	proyecto	final	debe	ser	enviado por	un	representante	del	grupo vía	Moodle en un archivo	.zip.  
	
Se	requiere que el	estudiante	(o	el	grupo	de	trabajo)	defina	un	proyecto	de	programación	en	lenguaje Python	que	cumpla	con	ciertas	características:  
• Su	proyecto	debe	ser	útil	para	resolver	un	problema	en	computación	científica utilizando	Scipy (https://www.scipy.org/scipylib/index.html)	 como “Backend”.	 El	 problema	 puede	 ser	 de	 calculo, visualización	o	transformación	de	datos.  
	
Algunos	módulos	de	Scipy	que	se	pueden	utilizar:  
* Integración	(scipy.integrate)
* Optimización	(scipy.optimize)
* Interpolación	(scipy.interpolate)
* Transformadas	de	Fourier	(scipy.fftpack)
* Procesamiento	de	señal	(scipy.signal)
* Álgebra	Lineal	(scipy.linalg)
* Rutinas	de	gráficos	dispersos	comprimidos	(scipy.sparse.csgraph)
* Estructuras	de	datos	espaciales	y	algoritmos	(scipy.spatial)
* Estadísticas	(scipy.stats)
* Procesamiento	de	imágenes	multidimensionales	(scipy.ndimage)

• Su	proyecto	debe	tener	un	“Frontend”	con	una	implementación	de	una	GUI	interactiva	(botones,	
menús,	etc).	Pueden	ser	cualquiera	de	las	vistas	en	clase	(WxPython	o	PyQT5),	o	alguna otra	
similar.	 Por	 la	 premura	 de	 tiempo	 se	 insta	 a usar	 interfaces	 de	 desarrollo	 rápido	 tipo	
WxFormBuilder	 (https://sourceforge.net/projects/wxformbuilder)	 	 y	 QT	 Designer	
(https://build-system.fman.io/qt-designer-download).  
 	
Se	debe	en Hacer una aplicación de una ventana con varios paneles (varias entradas y varias salidas):  

* Panel	#1:	Carga	varios	campos	y	calcula	el	comportamiento	de	un	
*sistema	dinámico,	por	ejemplo,	de	un	sistema	de	Lotka-Volterra	
*(Predado-presa)	o	un	sistema	de	masa	resorte.
* Panel	#2:	Visualiza	el	diagrama	de	estado	fase.
* Panel	#3:	Comportamiento	de	las	poblaciones.