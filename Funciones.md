# Funciones del código 
Funciones para la  simplificación del código: 
* LOGO: `void logo()` : es una función con la que mostramos el logo.

* MENU INICIO : permite que vuelva a salir el menú sin necesidad de volver a escribir todo el código.Además en él se distingue si el usuario ya se ha registrado o no, por ello le pasamos el codigo de usuario.
```
int menuinicio(int codigo) { //le pasamos el codigo de usuario
	int opcion;

	if (codigo == -1) {	//menÃº que saldrÃ¡ para usuarios no registrados
		printf("1-Registrarse\n");
		printf("2-Inicio de SesiÃ³n.\n");
		printf("3-Ver Cartelera\n");
		printf("4-Buscar obras\n");
		printf("5-Salir del Programa\n");

		scanf("%d", &opcion);
		//system("cls");
	}
	else { //menu que saldrÃ¡ a los usuaris que ya se han registardo
		printf("1-Ver Perfil\n");
		printf("2-Comprar entradas\n");
		printf("3 - Salir\n");
		scanf("%d", &opcion);
		opcion += 5; // Para hacerlo bonito y no quitar el 1 y el 2, pero que no se confunda con el 1 y el 2 de el otro.
	  //system("cls");
	}

	return opcion;
}
```
* INICIO : saluda al usuario teniendo en cuenta si es la primera vez que entra o no.
```
char inicio(int n) { // n es el numero de iteraciones que se hacen 
	//system("cls");
	if (n == 0) {// al empezar el programa, te sale el mensaje inicial
		logo();
		printf("Bienvenidos al Teatro La Ultima, introduzca la opcion que desee: \n");
	}
	else {
		(printf("Quiere hacer algo mas\n"));
	}
}
```