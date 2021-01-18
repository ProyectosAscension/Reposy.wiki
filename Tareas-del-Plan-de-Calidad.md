# Tareas del Plan de Calidad.
## RESOLVER UN EJERCICIO DE COMPLEJIDAD CICLOMATICA DE UNA VENTANA DE LA APLICACIÓN.

Para este ejemplo usaremos la ventana de iniciar sesión, con esta parte realizaremos la complejidad ciclo matica realizando nuestro grafo de continuación según la funcionalidad de la ventana.  
![](https://github.com/LuisGerardo814/Reposy/blob/master/imagen_wiki/tareas1.jpg)

![](https://github.com/LuisGerardo814/Reposy/blob/master/imagen_wiki/tareas2.jpg)

En forma de simplificar tenemos el funcionamiento del siguiente código, el cual pide como parámetro el correo de usuario y contraseña para poder iniciar sesión de lo contrario si no ingresamos dichos datos No iniciaría sesión hasta que se vuelva a solicitar el inicio de sesión, Se puede representar la operación ciclo matica como un bucle hasta que el usuario indique los datos correctos para ingresar al sistema. 

![](https://github.com/LuisGerardo814/Reposy/blob/master/imagen_wiki/tareas3.jpg)

![](https://github.com/LuisGerardo814/Reposy/blob/master/imagen_wiki/tareas4.jpg)

![](https://github.com/LuisGerardo814/Reposy/blob/master/imagen_wiki/tareas5.jpg)

En esta primera opción consiste en tomar el número de arista y restarlas con el número de nodos y agregándole un 2 en la formula 
Numero de arista = 7 
Numero de nodos= 7 
V (G)= 7-7+2=2 

## NODOS PREDICADOS 
Otra manera de calcular la complejidad ciclo matica es tomar los nodos predicados lo cuales son en donde se producen decisiones o una manera fácil de identificar, los que le salen 2 o más flechas, en este caso sería el nodo 2 Numero de nodos predicados = 1 (nodo 2) 
V(G)=1+1=2 
 
 
Regiones  
También tenemos esta manera de calcular la complejidad ciclo matica, el cual consiste en tomar las regiones. Las regiones son aquellas que se encuentran delimitadas por nodos y aristas, en este caso 1 entre los nodos 1, 2, 3 y F y por ultimo también se considera con región la parte externa del grafo  Numero de regiones = 1 interna/1 externa 
V(G)=1+1=2 
Como podemos observar el resultado siempre será 2 no importa la manera en que calculemos esta, es importante recalcar que el rango de complejidad ciclo matica está determinado por ciertos valores en donde:  

Complejidad ciclo matica 

	* Con valores de 1-10 es de bajo riesgo o simple 
	* Con valores de 11-20 riesgo medio o algo complejo 
	* Con valores de 21-50 riesgo alto  

En nuestro caso el resultado que obtuvimos es de 2 por lo que entendemos que nuestra complejidad ciclo matica es baja. 


