# Tutorial EGIT 

### **1. Introducción**

Esto es un tutorial sobre el manejo del plug-in EGIT para eclipse. En primer lugar, se da por supuesto que dicho plug-in se encuentra instalado y cofigurado correctamente en tu ordenador y que ya se ha clonado un repositorio de github en tu maquina. De esta forma, se van a explicar aspectos relacionados con la compartición (subida/bajada) de proyectos, ficheros, sus posibles conflictos, así como distintos mensajes de error.

### **2. Aprendiendo a subir un proyecto**

Para subir un nuevo proyecto a tu repositorio, tienes que hacer click derecho en tu proyecto - Team - Share Project... A continuación selecciona la opción "Git" y después el repositorio que quieras (no hay capturas porque es super easy gg noobs ;D) Hala, subido.

### **3. Subiendo modificaciones**

![](http://www.ceciliaruizcoach.com/#!%C2%BFCaballo-campesino-o-pe%C3%B3n/c1w0l/551d4a540cf21933cd2fa008)
En primer lugar, para subir una modificación, el proyecto tiene que estar "up to date" con el repositorio, para ello seguir los siguientes pasos:

1. Boton derecho en el proyecto - Team - Fetch from Upstream. Así se mostrara un mensaje con las modificaciones realizadas por otras personas en el proyecto. Si no hay ninguna es que el proyecto está listo para ser actualizado, en caso contrario, se obtendrá una respuesta del siguiente estilo (con la correspondiente marca en el proyecto en el explorador de proyectos).



Ahora que ya sabes que tienes que actualizar, si intentas hacer pull y hay diferencias no va a salir bien. Intenta hacer commit y push (boton derecho - Team - Commit). Si ha habido cambios recibirás la siguiente respuesta:



2. Una vez comprobado que hay que actualizar el proyecto, boton derecho - Team - Pull. Aqui viene lo bueno, la salsita, los quebraderos de cabeza. Pueden obtenerse 3 resultados (de los cuales tenga conocimiento el increiblemente buena persona gestor de configuraciones). A saber:

* Result: Fast-forward, esto es, el pull ha ido como la seda, ya puedes subir tus mierdas.
	Solucion: Nada, ya puedes subir lo que quieras :D
* Result: Conflicting, es decir, liadita en algun fichero (distinta version local que en remoto).
	
		
	
Solucion: boton derecho en el proyecto - Team - Merge Tool. Así se mostrará una pantalla con ambos ficheros en conflicto y se modifica manualmente el codigo para que queden igual:
		

	
**PASO IMPORTANTE:** una vez modificado y arreglado el conflicto manualmente, toca avisarle al señor eclipse. Esto se hace asi: boton derecho en el fichero con conflicto - Team - Add to index. De esta forma verás como el icono de conflicto desaparece y en su lugar estará un icono raro negro (jeje). Ahora ya solo queda hacer un commit and push del proyecto y listo, tus fichero nuevos se subirán y el posible conflicto quedará resuelto.
	
* Result: Failed (en rojito), o lo que es lo mismo, se ha liado la cosa y hay que echar el freno.
	
	Solucion: boton derecho en el proyecto - Team - Reset... y lo configuras así. Se van a borrar archivos no commiteados del repositorio local, asi que hay que guardar copia de seguridad.
	

	
	De esta forma el estado del proyecto local vuelve al del ultimo commit. A continuación se puede hacer pull del repositorio y volver a incluir los archivos modificados para subir.