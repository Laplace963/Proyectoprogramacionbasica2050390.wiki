Una función es un bloque de código que reaiza alguna operación. Una función puede definir opcionalmente parametros de entrada que permite a los llamadores pasar argumentos a la función. Una función también puede devolver un valor como salida.

Ejemplo:

#include <iostream>
#include <stdio.h>
#include <conio.h>
#include <math.h>
#include <cmath>

using namespace std;

int suma(int n1, int n2);

int main() 
{
	int x, y;
	scanf_s("%d %d", &x, &y);
	printf("Resultado: %d", suma(x, y));
}

int suma(int n1, int n2)
{
	int res;
	res = n1 + n2;
	return res;
}