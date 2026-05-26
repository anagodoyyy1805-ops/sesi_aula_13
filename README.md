# Aula 13

# Atividade 1
```c
#include <stdio.h>
#include <conio.h>

float soma(float a, float b)
{
    return a + b;
}

float subtracao(float a, float b)
{
    return a - b;
}

float multiplicacao(float a, float b)
{
    return a * b;
}

float divisao(float a, float b)
{
    return a / b;
}

int main()
{
    float n1, n2;
    int op;

    printf("Digite o primeiro numero: ");
    scanf("%f", &n1);

    printf("Digite o segundo numero: ");
    scanf("%f", &n2);

    printf("\n1 - Soma");
    printf("\n2 - Subtracao");
    printf("\n3 - Multiplicacao");
    printf("\n4 - Divisao");
    printf("\nEscolha uma opcao: ");
    scanf("%d", &op);

    if(op == 1)
        printf("Resultado = %.2f", soma(n1, n2));

    else if(op == 2)
        printf("Resultado = %.2f", subtracao(n1, n2));

    else if(op == 3)
        printf("Resultado = %.2f", multiplicacao(n1, n2));

    else if(op == 4)
    {
        if(n2 != 0)
            printf("Resultado = %.2f", divisao(n1, n2));
        else
            printf("Divisao por zero!");
    }

    else
        printf("Opcao invalida!");

    getch();
    return 0;
}
```
