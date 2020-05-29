# Funciones del código 
### Funciones para la  simplificación del código: 
* LOGO: `void logo()` : es una función con la que mostramos el logo.

* MENU INICIO : permite que vuelva a salir el menú sin necesidad de volver a escribir todo el código.Además en él se distingue si el usuario ya se ha registrado o no, por ello le pasamos el codigo de usuario.
```
int menuinicio(int codigo) { //le pasamos el codigo de usuario
	int opcion;

	if (codigo == -1) {	//menu que saldrá para usuarios no registrados
		printf("1-Registrarse\n");
		printf("2-Inicio de Sesión.\n");
		printf("3-Ver Cartelera\n");
		printf("4-Salir del Programa\n");

		scanf("%d", &opcion);
		//system("cls");
	}
	else { //menu que saldrá a los usuaris que ya se han registardo
		printf("1-Ver Perfil\n");
		printf("2-Comprar entradas\n");
		printf("3 - Salir\n");
		scanf("%d", &opcion);
		opcion += 4; // Para hacerlo bonito y no quitar el 1 y el 2, pero que no se confunda con el 1 y el 2 de el otro.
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

## Funciones para cada opción del menú
### Registro
En esta función se le piden todos los datos al usuario para así completar su perfil y poder disponer de un usuario y contraseña.

_llamada_: `registro(usuarios, &num_usuarios);`

A esta función le pasamos el vector de estructuras que guarda los usuarios y por referencia le pasamos el numero de usuarios. Utilizamos un puntero pues esta función modifica el valor de la variable num_usuarios y queremos que el valor se siga manteniendo una vez se acabe la función.
```
void registro(struct usuario_estructura usuarios_completo[], int *n) {

	int  aux_2 = 0, aux_1, k;
	char contrasena2[25];

	system("cls");

	printf("------------------REGISTRARSE------------------\n");
	printf("Introducir nombre:\n");
	scanf("%s", usuarios_completo[*n].nombre);


	printf("Introducir primer apellido:\n");
	getchar();	scanf("%s", usuarios_completo[*n].apellido1);

	printf("Introducir segundo apellido:\n");
	getchar();	scanf("%s", usuarios_completo[*n].apellido2);

	usuarios_completo[*n].num_entradas = 0; //el numero de entradas  compradas cuando te regitras es 0 siempre

											//Usuario
	printf("Introducir nombre de usuario (mÃ¡ximo 25 caracteres):\n");
	aux_1 = 0;
	do {
		getchar();
		scanf("%s", usuarios_completo[*n].nom_usuario);
		for (k = 0; k < *n; k++) { //comparamos el el nombre de usuario no estÃ© ya cogido por otra persona
			if (strcmp(usuarios_completo[*n].nom_usuario, usuarios_completo[k].nom_usuario) == 0) {
				printf("El usuario ya es existente, por favor introduzca uno nuevo\n");
				aux_1 = 1;
				break;
			}
			else aux_1 = 0;
		}
	} while (aux_1 == 1);

	//ContraseÃ±a
	do {
		printf("Introducir contraseÃ±a (mÃ¡ximo 25 caracteres):\n");
		do {
			getchar();
			scanf("%s", usuarios_completo[*n].contrasena);

			if (strlen(usuarios_completo[*n].contrasena) < 4) {
				printf("Su contraseña es muy insegura, por favor introduzca mÃ¡s de 3 caracteres\n");
			}
		} while (strlen(usuarios_completo[*n].contrasena) < 4);

		printf("Introducir contraseÃ±a por segunda vez:\n");
		getchar();
		scanf("%s", contrasena2);
		if (strcmp(usuarios_completo[*n].contrasena, contrasena2) != 0) {
			printf("Las contraseÃ±as introducidas son distintas, por favor comience el proceso de nuevo\n");
			aux_2 = 1;
		}
		else aux_2 = 0;

	} while (aux_2 == 1);
	(*n)++; //aumentar usuarios //aumentamos el numero de usuario una vez que el registro se ha hecho con exito.

	printf("¡SE HA REGISTRADO CON EXITO!\n");
	printf("------------------------------\n");
	Sleep(500);
	system("cls");

}
```
### Inicio de sesión
Esta función sirve para pedir el usuario y la contraseña.

_llamada_ : `login(usuarios, num_usuarios, &cod_usuario, cartelera, num_obras, &fin, &cont); `

A esta función se le pasan un montón de variables por que dentro hay otra función que las necesita.Se le pasan los dos vectores de estructuras y el numero que hay de cada. La variable cod_usuario se pasa por referencia porque es un valor que modifica la función y que luego necesitamos ese valor en el main.
Las variables fin y cont tambien se pasan por referencia pues tambien se modifica su valor.

```
void login(struct usuario_estructura usuarios_completo[], int n, int *codigo, struct teatro cartelera[], int num_obras, int *fin, bool *cont) {
	int intentos = 0;
	//int n = 0; // numero de usuarios guardados en el fichero
	int j = 0;
	char logusuario[25], logcontr[25];

	while (intentos < 5) {
		system("cls");
		intentos++;
		if (intentos == 4) {
			printf("NÃºmero de intentos agotados. Saliendo del programa...\n"); //como el programa se acaba si te equivocas de contraseÃ±a, hay que pasar todas las variables a la funcion exitProg, que al estar dentro de otra funcion, hay que pasarle tambien a la funcion login todo las variables
			exitProg(usuarios_completo, n, fin, cont, n, cartelera, num_obras);  //no ponemos & delante de fin ni del booleano porque ya estamos pasando por refencia porque estamos dentro de otra funcion a la que ya le hemos hecho el paso por referenca de tales variables
		}

		printf("NÃºmero de intentos restantes: %d.\n", 4 - intentos);
		printf("Introducir usuario:\n");
		getchar();
		scanf("%s", logusuario);
		printf("Introducir contrasena:\n");
		getchar();
		scanf("%s", logcontr);
		for (j = 0; j < n; j++) {
			if (strcmp(logusuario, usuarios_completo[j].nom_usuario) == 0 && strcmp(logcontr, usuarios_completo[j].contrasena) == 0) {
				*codigo = j; //El numero de registrado del usuario que login. Como estamos editando el valor, y queremos que luego en el main mantenga el valor, usamos punteros.
				printf("%d", *codigo); //comprobacion
				intentos = 5;
				break;
			} //if
		} //for
	} //while
	system("cls");
	printf("Iniciando sesion\n");
	Sleep(500);
	system("cls");
	printf("Iniciando sesion .\n");
	Sleep(500);
	system("cls");
	printf("Iniciando sesion . .\n");
	Sleep(500);
	system("cls");
	printf("Iniciando sesion . . .\n");
	Sleep(500);
}
```
### Ver Cartelera
Esta función muestra las obras que hay disponibles en el teatro.

_llamada_ : `showCartelera(cartelera, num_obras);`

Se le pasan el vector de estructuras donde se han guardado los datos del fichero y el numero de obras.
```
void showCartelera(struct teatro cartelera[], int i) {
	int n = 0;
	//system("cls");
	printf("------------------OBRAS------------------\n");
	for (n = 0; n < i; n++) {
		printf("Codigo de la obra: %d \n", n + 1);
		printf("OBRA: %s \n", cartelera[n].obra);
		printf("Numero de asientos disponibles: %d \n", cartelera[n].asientos);
		printf("\n");
	}
	//Esto lo utlizamos para que no salga el menu mientras se muestran las obras por pantalla
	getchar();
	printf("-----------------------------------------");
	getchar();
	//system("cls");
}
```

### Ver Perfil
Esta opción solo está en el menú que sale una vez hayas iniciado sesión. Con ella puedes ver los datos de tu perfil.

_llamada_ : `seeProfile(usuarios, cod_usuario); `

Se le pasa el vector de estructuras de usuarios y el código de usuario para que la función te muestre solo tu perfil.El valor del codigo de usuario se le ha asociado en el momento que entras inicias sesión.
```
void seeProfile(struct usuario_estructura usuarios_completo[], int codigo) {

	system("cls");
	printf("------PERFIL DE USUARIO------\n");
	printf("Nombre:  %s\n", usuarios_completo[codigo].nombre);
	printf("Apellidos:  %s %s\n", usuarios_completo[codigo].apellido1, usuarios_completo[codigo].apellido2);
	printf("Codigo Usuario:  %d\n ", codigo);
	printf("Numero de entradas compradas:  %d\n", usuarios_completo[codigo].num_entradas);

	getchar();
	printf("------------------------------");
	getchar();

	system("cls");
}
```
### Comprar Entradas
En esta función se pide al usuario cuantas entradas quiere comprar y de qué obra.
_llamada_ : `comprarObra(usuarios, cod_usuario, cartelera, num_obras); `

Se le pasan ambos vectores y el codigo de usuario para que se guarden las obras compradas en su perfil.
```
void comprarObra(struct usuario_estructura usuarios_completo[], int codigo, struct teatro cartelera[], int num_obras) {
	int cod_obra = 0;
	int entradas = 0;

	printf("-------COMPRA DE ENTRADAS------- \n");

	printf("Introduzca el CODIGO de la obra que quiere comprar:\n");
	scanf("%d", &cod_obra);

	while (cod_obra > num_obras) {
		printf("Ese codigo no correspone a ninguna obra.\n");
		printf("Vuelve a introducir el codigo: \n");
		scanf("%d", &cod_obra);
	}
	printf("Usted ha elegido la obra: %s \n", cartelera[cod_obra - 1].obra); // restamos 1 porque estan almacenadas desde el 0 pero para que en el menú quedé bonito, le hemso sumado 1.

	printf("¿Cuantas entradas desea comprar? \n");
	scanf("%d", &entradas);
	while (entradas >= cartelera[cod_obra - 1].asientos) {
		printf("No hay ese numero de asientos disponibles.\n");
		printf("Vuelve a introducir el numero de entradas que desea comprar: \n");
		scanf("%d", &entradas);
	}

	printf("Usted ha comprado %d entradas para la obra: %s \n", entradas,cartelera[cod_obra - 1].obra);
	printf("-------------------------------- \n");
	Sleep(500);
	usuarios_completo[codigo].num_entradas += entradas; // sumamos las entradas compradas a el total de entradas compradas por el usuario
	cartelera[cod_obra - 1].asientos -= entradas; // restamos las entradas compradas por el usuario al numero total de entradas disponibles 

	system("cls");
}
```

### Salir de programa
En esta función se guarda todo lo almacenado en los vectores de estructuras es sus respectivos ficheros. Además, se modifican los valores de fin y cont, para que se salga del bucle y se cierre el programa.

_llamada_ : `exitProg(usuarios, &fin, &cont, num_usuarios, cartelera, num_obras); `

Fin y cont se le pasa por referncia porque modifica su valor.
```
int aux = 0;

	printf("Saliendo del programa...\n");

	FILE *f_usuarios, *f_cartelera; //volvemos a abrir los ficheros
	f_usuarios = fopen("listaUsuarios.txt", "wb");
	f_cartelera = fopen("cartelera.txt", "w");

	//COPIAMOS TODOS LOS CAMBIOS Y LO QUE NO HA SIDO CAMBIADO OTRA VEZ A LOS FICHEROS
	fwrite(usuarios_completo, sizeof(struct usuario_estructura), num_usuarios, f_usuarios); //reescribimos en el fichero todos los usuarios antiguos mas el nuevo
	for (aux = 0; aux < num_obras; aux++) {//copiamos linea a linea al fichero que guarda las obras, hasta que llega al numero total de obras
		fprintf(f_cartelera, "%d %s\n", cartelera[aux].asientos, cartelera[aux].obra);
	}

	fclose(f_usuarios); //cerramos los ficheros
	fclose(f_cartelera);
	*fin = 1; // cambiamos lo valores de fin y el booleano para que el programa se cierre (como queremos utilizar el nuevo valor en el main, usamos punteros)
	*cont = false;
}
```
En esta función abrimos los ficheros otra vez y utilizamos la función fwrite () para copiar en el fichero en modo binario y la función fprintf() para copiar en el fichero en modo texto.Copiamos con la misma separación con la que hemos leído, es decir, numAsientos nombreObra. Cuando acabamos, se cierran otra vez los ficheros.