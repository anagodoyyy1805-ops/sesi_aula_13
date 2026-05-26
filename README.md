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

# atividade 2

```c
#include <stdio.h>
#include <conio.h>

int fatorial(int n)
{
    int fat = 1;

    for(int i = 1; i <= n; i++)
    {
        fat = fat * i;
    }

    return fat;
}

int main()
{
    int num;

    printf("Digite um numero inteiro: ");
    scanf("%d", &num);

    printf("Fatorial = %d", fatorial(num));

    getch();
    return 0;
}
```

# atividade 3
```c
#include <stdio.h>
#include <conio.h>

int primo(int n)
{
    if(n <= 1)
        return 0;

    for(int i = 2; i < n; i++)
    {
        if(n % i == 0)
            return 0;
    }

    return 1;
}

int main()
{
    int num;

    printf("Digite um numero: ");
    scanf("%d", &num);

    if(primo(num))
        printf("O numero e primo");
    else
        printf("O numero nao e primo");

    getch();
    return 0;
    
}
```

# atividade 4

```c
#include <stdio.h>
#include <conio.h>

float media(int v[], int tamanho)
{
    int soma = 0;

    for(int i = 0; i < tamanho; i++)
    {
        soma += v[i];
    }

    return (float)soma / tamanho;
}

int main()
{
    int n;
    int vetor[100];

    printf("Digite o tamanho do array: ");
    scanf("%d", &n);

    for(int i = 0; i < n; i++)
    {
        printf("Digite o elemento %d: ", i + 1);
        scanf("%d", &vetor[i]);
    }

    printf("Media = %.2f", media(vetor, n));

    getch();
    return 0;
}
```
# atividade 5
```c
#include <stdio.h>
#include <conio.h>

void ordenar(int v[], int tamanho)
{
    int temp;

    for(int i = 0; i < tamanho - 1; i++)
    {
        for(int j = i + 1; j < tamanho; j++)
        {
            if(v[i] > v[j])
            {
                temp = v[i];
                v[i] = v[j];
                v[j] = temp;
            }
        }
    }
}

int main()
{
    int n;
    int vetor[100];

    printf("Digite o tamanho do array: ");
    scanf("%d", &n);

    for(int i = 0; i < n; i++)
    {
        printf("Digite o elemento %d: ", i + 1);
        scanf("%d", &vetor[i]);
    }

    ordenar(vetor, n);

    printf("\nArray ordenado:\n");

    for(int i = 0; i < n; i++)
    {
        printf("%d ", vetor[i]);
    }

    getch();
    return 0;
}
```
