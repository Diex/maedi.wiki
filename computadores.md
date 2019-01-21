

el ser humano busca patrones. le es grato encontrar y crear estructuras.  
lo "binario" es central para entender como funcionan las computadoras.  
parecería que le gusta ordenar :
	sorting algorithms

> Zátonyi, M., & Zátonyi, M. (2002). El pensamiento dialéctico y las dos vertientes. En Una estética del arte y el diseño de imagen y sonido. Buenos Aires, Argentina: Kliczkowski.

la idea del caos y el orden.  
orden y desorden.
lo apolineo y lo dionisíaco. la dualidad... cuaquiera esta sea.  


> Weiser, W. (1962). Organismos, Estructuras, Máquinas. 1st ed. Buenos Aires: Editorial Universitaria de Buenos Aires.

las máquinas copian por analogía las funciones de los seres vivos.
¿que pasa con las funciones que no son definibles? p.22 idea del enamorado.


codificación numerica

> Richard, W. (1976). I Ching: El Libro de las Mutaciones.
> por que usar binario. computerphile

	leibniz y el sistema binario
	Explication de l’Arithmétique Binaire

	boole y la lógica booleana
	> THE LAWS OF THOUGHT - Boole
	> THE MATHEMATICAL ANALYSIS OF LOGIC - Boole -36884-pdf




## algorítmo



	david hilbert (fines de s XIX)
	todo puede ser suceptible de ser :
		resuelto
		probado que no puede resolverse.
		(todo tienen una respuesta verdadera o falsa dentro del sistema)

		ackerman function





	godel
	prueba que no todo es suceptible de ser resuelto (teorema de la incompletitud. 1931)

	alonso church

	alan turing



	problemas de tipo P (polinominal)
		faciles de calcular

	problemas de tipo NP (no polinominal)
		dificiles de calcular
		faciles de probar

	P=NP ?
	P != NP

	factoreo
		multiplos de números primos

	el problema se incrementa con el crecimiento de los números (cuanto mas grandes son los números mas dificil es resolverlo)


	Code vs Data (Metaprogramming) - Computerphile


	vanebar bush
	memex


### desarrollo de la computadora

	antikitera
	pascal/babbage.

computadoras electromecánicas
computadoras electrónicas (valvulas)
computadoras de estado solido (transistor)
computadoras integradas








### idea de algorítmo

	instruir a la computadora para que haga algo.
	lenguajes de bajo y alto nivel

		computadoras y algoritmos
		CS107

		assembler
		C/C++	(imperativo)
		lisp/scheme (tipo lamda)

	lenguajes de programación
	c/lisp


	https://es.wikipedia.org/wiki/Charles_Sanders_Peirce#Concepci%C3%B3n_tri%C3%A1dica_del_signo



### algorítmos particulares

  Asymptotic Notation
  Recursion
  Sorting
  	
  	las computadoras son máquinas eficaces para ordenar cosas
	https://panthema.net/2013/sound-of-sorting/

  Sequential Searching
  Graph Searching
  Applied Algorithms




/////////////////////////////////////////////////////////////////////
RESUMEN:
/////////////////////////////////////////////////////////////////////


La naturaleza matemática ya propone problemas que son irresolubles.
A esos problemas irresolubles se les suman los problemas no algoritmizables, es decir problemas que no pueden ser resueltos por una computadora (de capacidades finitas (estados y memoria finita) - máquina de turing que define una y todas las computadoras matematicamente)

la definición de algoritmo en wikipedia es superb:
https://en.wikipedia.org/wiki/Algorithm

y el artículo sobre máquina de turing también
https://en.wikipedia.org/wiki/Turing_machine

el problema de la detención es un problema no algoritmizable:
https://en.wikipedia.org/wiki/Halting_problem


	-------------------------
	teoría de la complejidad:

	Los problemas P son los que se pueden resolver en un número razonable de pasos y que son proporcionales al tamaño del problema. Por ejemplo, contar todos los números pares del 1 al 1000 te llevaría 10 veces más tiempo que del 1 al 10. 

Los problemas NP son los que aumentan exponencialmente con el tamaño del problema. Por ejemplo, acomodar los números del 1 al 4 (24 maneras) te puede llevar tal vez un minuto, pero acomodar los números del 1 al 8 (40320 maneras) te llevará mucho más, a pesar de que 8 es apenas dos veces mayor que 4. Este tipo de problemas llega el momento que se consideran insolubles porque para resolverlos necesitarías más tiempo del que hay en el Universo.

	P=NP ?
	P != NP

	P:
	 decision problems that can be solved by a deterministic Turing machine using a polynomial amount of computation time, or polynomial time.

	maximo comun divisor
	factoreo
		multiplos de números primos

	el problema se incrementa con el crecimiento de los números (cuanto mas grandes son los números mas dificil es resolverlo)

	NP:
	NP is the set of decision problems for which the problem instances, where the answer is "yes", have proofs verifiable in polynomial time.[2][Note 1]

lógica binaria 
	leibniz (Explication de l'Arithmétique Binaire - 1703)
	bool (The Mathematical Analysis of Logic - algebra de boole - 1847)
	church/turin (1937)
		>>> problema de la digitalización.

