# Testes adicionados
Além de resolvermos 4 testes já contidos no repositório, adicionamos 28 testes para o tratamento de funções anônimas e outros casos. Segue a descrição dos testes adicionados.

## Testes de funções anônimas

### lambdaExpressions01.c
```
#include <stdio.h>
#include <stdbool.h>

#define x lambda_0
#define y lambda_1

int lambda_0(int a) {
    return a + 10;
}
int lambda_1(int a, int b) {
    return a + b;
}
int main() {}
```

Este código em C demonstra o uso de macros para renomear funções de maneira semelhante ao conceito de funções lambda encontrado em outras linguagens. Embora C não suporte diretamente lambdas, o código faz uso de diretivas de pré-processamento para criar atalhos práticos para funções.

* Macros x e y: São definidos como atalhos para as funções lambda_0 e lambda_1.
* lambda_0: Soma 10 a um valor inteiro fornecido como argumento.
* lambda_1: Soma dois números inteiros fornecidos.

O código inclui essas duas funções e uma função main, que está vazia, mas necessária para a execução de um programa C.
***
### lambdaExpressions02.c
```
#include <stdio.h>
#include <stdbool.h>

#define x lambda_0

int lambda_0() {
    return 1 * 2;
}
int main() {}
```

O código ilustra a definição de uma função simples e o uso de macros. 

Este código em C define uma função chamada lambda_0, que retorna o resultado da multiplicação de 1 por 2 (ou seja, 2). A macro x é definida para referenciar essa função, embora não seja utilizada. 

***
### lambdaExpressions03.c
```
#include <stdio.h>

typedef int (*ld)(int);
int lambda_0(int a) {
    return a + 10;
}
int main() {
    ld x;
    x = lambda_0;
}
```

O código demonstra o uso de ponteiros de função em C. Este código em C define um ponteiro de função ld, que aponta para uma função chamada lambda_0. A função lambda_0 recebe um inteiro e retorna esse valor incrementado em 10.

***
### lambdaExpressions04.c
```
#include <stdio.h>
#include <stdbool.h>

#define x lambda_0
#define y lambda_1
#define z 10
#define w 5

int lambda_0(int a) {
    return a + 10;
}
int lambda_1(int a, int b) {
    return a + b;
}
int main() {
    x(z);
    y(z, w);
}
```
### lambdaExpressions04.oberon
```
MODULE LambdaExpressions01;


CONST
  x = (a: INTEGER) => a + 10;
  y = (a: INTEGER, b: INTEGER) => a + b;
  z = 10;
  w = 5;

BEGIN
  x(z);
  y(z,w)

END
END LambdaExpressions01.
```

Este código em C e Oberon utiliza macros para simplificar a chamada de funções e definir constantes. 

As macros x e y referenciam as funções lambda_0 e lambda_1, respectivamente, enquanto z e w são definidas como constantes (10 e 5). 

Na função main, x(z) chama lambda_0 com z (resultando em 20), e y(z, w) chama lambda_1 com z e w (resultando em 15). O código ilustra o uso de macros para melhorar a legibilidade.


***
### lambdaExpressions05.c
```  
#include <stdio.h>
#include <stdbool.h>

#define multiply lambda_0
#define subtract lambda_1
#define x 7
#define y 3

int lambda_0(int a, int b) {
    return a * b;
}
int lambda_1(int a, int b) {
    return a - b;
}
int main() {
    multiply(x, y);
    subtract(x, y);
}
```
### lambdaExpressions05.oberon
```
MODULE LambdaExpressions05;


CONST
  multiply = (a: INTEGER, b: INTEGER) => a * b;
  subtract = (a: INTEGER, b: INTEGER) => a - b;
  x = 7;
  y = 3;

BEGIN
  multiply(x, y);
  subtract(x, y)
END

END LambdaExpressions05.
```

Este código em C e Oberon utiliza macros para simplificar chamadas de funções. As macros multiply e subtract referenciam as funções lambda_0 e lambda_1, que realizam multiplicação e subtração, respectivamente. 

As constantes x e y são definidas como 7 e 3. Na função main, multiply(x, y) calcula o produto de 7 e 3, enquanto subtract(x, y) calcula a diferença entre 7 e 3. O código demonstra o uso de macros para aumentar a legibilidade.


***
### lambdaExpressions06.c
```  
#include <stdio.h>
#include <stdbool.h>

#define divide lambda_0
#define addReal lambda_1
#define x 10.5
#define y 2.5

float lambda_0(float a, float b) {
    return a / b;
}
float lambda_1(float a, float b) {
    return a + b;
}
int main() {
    divide(x, y);
    addReal(x, y);
}
```

### lambdaExpressions06.oberon
```
MODULE LambdaExpressions03;


CONST
  divide = (a: REAL, b: REAL) => a / b;
  addReal = (a: REAL, b: REAL) => a + b;
  x = 10.5;
  y = 2.5;

BEGIN
  divide(x, y);
  addReal(x, y)
END

END LambdaExpressions03.
```

Este código em C e Oberon define funções para divisão e adição de números de ponto flutuante, usando macros para simplificar as chamadas. As macros divide e addReal referenciam as funções lambda_0 e lambda_1, que realizam divisão e adição, respectivamente. 

As constantes x e y são definidas como 10.5 e 2.5. Na função main, divide(x, y) calcula 10.5 dividido por 2.5, enquanto addReal(x, y) calcula a soma de 10.5 e 2.5. O código ilustra o uso de macros para melhorar a legibilidade e a funcionalidade.

***
### lambdaExpressionsTC05.c
```  
#include <stdio.h>
#include <stdbool.h>

#define x lambda_0

int lambda_0(int a) {
    return a + 10;
}
int main() {}

```  

Este código em C define uma função chamada lambda_0, que recebe um inteiro a e retorna a + 10. A macro x é definida para referenciar a função lambda_0, mas não é utilizada no código. A função main está presente, mas vazia, sem executar nenhuma operação. O código ilustra a definição de uma função simples e o uso de macros.

## Testes gerais

### WRITEFile.c
```  
#include <stdio.h>

void write_file(const char *filename, const char *content) {
    FILE *file = fopen(filename, "w");  
    if (file != NULL) {
        fprintf(file, "%s\n", content); 
        fclose(file);               
    } else {
        printf("Erro ao abrir o arquivo para escrita.\n");
    }
}

int main() {
    const char *x = "src/test/resources/stdlib/plainFile.txt";
    const char *y = "Lorem ipsum dolor sit amet, consectetur adipiscing elit.";
    write_file(x, y);
    return 0;
}
``` 
Este código em C define a função write_file, que grava um texto em um arquivo. Na função main, o caminho do arquivo e o conteúdo "Lorem ipsum..." são definidos, e write_file é chamada para escrever o texto no arquivo. 

Se a abertura do arquivo falhar, uma mensagem de erro é exibida.

***
### STRINGTOREALTest.c
```  
#include <stdio.h>
#include <stdlib.h>  

int main() {
    const char *x = "-8.0";  
    const char *w = "2.5";   
    float y, z;
    char *endptr;  
    y = strtof(x, &endptr);  
    z = strtof(w, &endptr);
  
    printf("Valor de x: %s, convertido para y: %.2f\n", x, y);
    printf("Valor de w: %s, convertido para z: %.2f\n", w, z);
    return 0;
}

``` 

Este código em C converte as strings "-8.0" e "2.5" em valores de ponto flutuante usando a função strtof. Os resultados são armazenados em y e z, e o programa exibe os valores originais e convertidos formatados com duas casas decimais.

***
### STRINGTOINTTest.c
```  
#include <stdio.h>
#include <stdlib.h>  

int main() {
    const char *x = "-8";   
    const char *w = "2";   
    int y, z;
    char *endptr;  
    y = (int)strtol(x, &endptr, 10);  
    z = (int)strtol(w, &endptr, 10);  

    printf("Valor de x: %s, convertido para y: %d\n", x, y);
    printf("Valor de w: %s, convertido para z: %d\n", w, z);
    return 0;
}

``` 

Este código em C converte as strings "-8" e "2" em valores inteiros usando a função strtol. Os resultados são armazenados em y e z, e o programa exibe os valores originais e os correspondentes convertidos formatados como inteiros.

***
### READFILETest.c
```  
#include <stdio.h>
#include <stdlib.h>

#define BUFFER_SIZE 256  // Tamanho do buffer para leitura de linhas

char *read_file(const char *filename) {
    FILE *file = fopen(filename, "r");  
    if (file == NULL) {
        return NULL;  
    }
    
    char *content = malloc(BUFFER_SIZE * sizeof(char));
    if (content == NULL) {
        fclose(file);
        return NULL;  
    }
    
    size_t total_read = 0;
    while (fgets(content + total_read, BUFFER_SIZE, file) != NULL) {
        total_read += strlen(content + total_read);
    }
    fclose(file);  
    return content;  
}
int main() {
    const char *x = "src/test/resources/stdlib/plainFile.txt";
    char *y;
    
    y = read_file(x);
    if (y != NULL) {
        printf("Conteúdo do arquivo:\n%s", y);
        free(y); 
    } else {
        printf("Erro ao ler o arquivo.\n");
    }
    return 0;
}

``` 
Este código em C lê o conteúdo de um arquivo e o armazena em uma string. A função read_file abre o arquivo, aloca memória para o conteúdo e lê o arquivo linha por linha. Na função main, o caminho do arquivo é definido, a função é chamada, e o conteúdo é exibido se a leitura for bem-sucedida. A memória alocada é liberada após o uso.

***
### ODDTest.c
```  
#include <stdio.h>
#include <stdbool.h>  

bool is_odd(int number) {
    return number % 2 != 0;  
}

int main() {
    int x = 10;
    int y = 11;
    bool z, w;
   
    z = is_odd(x);
    w = is_odd(y);
   
    printf("Valor de x: %d, é ímpar: %s\n", x, z ? "true" : "false");
    printf("Valor de y: %d, é ímpar: %s\n", y, w ? "true" : "false");
    return 0;
}

``` 
***
### FLRTest.c

``` 
#include <stdio.h>
#include <math.h>  

int main() {
    double x, y;
    int z, w;
  
    w = (int)50.1;  
    x = 10.8;
    y = floor(x);   
    z = floor((double)w); 
 
    printf("Valor de x: %.1f\n", x);
    printf("Valor de y (FLOOR de x): %.1f\n", y);
    printf("Valor de w: %d\n", w);
    printf("Valor de z (FLOOR de w): %d\n", z);
    return 0;
}
``` 

Este código em C verifica se um número é ímpar. A função is_odd retorna true se o número for ímpar e false caso contrário. Na função main, os valores 10 e 11 são testados, e os resultados são exibidos, indicando se cada número é ímpar.

Este código em C utiliza a função floor para arredondar números para o menor inteiro. O valor de x (10.8) é arredondado para y, e o valor de w (50.1 convertido para inteiro) é arredondado para z. Os valores de x, y, w e z são exibidos no final.

***
### APPENDFILETest.c

``` 
#include <stdio.h>
#include <string.h>
void write_file(const char *filename, const char *content) {
    FILE *file = fopen(filename, "w");  
    if (file != NULL) {
        fprintf(file, "%s\n", content);  
        fclose(file);                  
}
void append_file(const char *filename, const char *content) {
    FILE *file = fopen(filename, "a");  
    if (file != NULL) {
        fprintf(file, "%s\n", content);  
        fclose(file);                  
    }
}
void read_file(const char *filename) {
    FILE *file = fopen(filename, "r");  
    char line[256];                    
    if (file != NULL) {
        printf("Conteúdo do arquivo %s:\n", filename);
        while (fgets(line, sizeof(line), file)) {
            printf("%s", line); 
        }
        fclose(file);  
    }
}
int main() {
    const char *x = "src/test/resources/stdlib/plainFile.txt";
    const char *y = "Lorem ipsum dolor sit amet, consectetur adipiscing elit.";
    const char *z = "Testando append";
    
 
    write_file(x, y);
    
  
    append_file(x, z);
    
   
    read_file(x);
    return 0;
}
``` 

Este código em C manipula arquivos para escrita, anexação e leitura de conteúdo. A função write_file cria um arquivo e escreve o conteúdo fornecido. 

A função append_file anexa conteúdo a um arquivo existente. A função read_file lê e exibe o conteúdo de um arquivo linha por linha. Na função main, um arquivo é criado com texto inicial, um novo texto é anexado e, em seguida, o conteúdo do arquivo é lido e exibido.

***
### userTypeSimple07.c

``` 
void initialize_array(simple pogArray) {
    int i = 0;
    do {
        pogArray[i] = i * 5;
        i++;
    } while (i < SIZE);
}
int main() {
    simple pogArray;  
    initialize_array(pogArray);
  
    for (int i = 0; i < SIZE; i++) {
        printf("pogArray[%d] = %d\n", i, pogArray[i]);
    }
    return 0;
}
``` 

Este código em C inicializa um array chamado pogArray. A função initialize_array preenche o array com múltiplos de 5, usando um loop do-while. Na função main, o array é inicializado e, em seguida, os valores de cada índice do array são exibidos.

***
### pointerAssign2.c

``` 
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char nome[100];  
    int idade;
} Aluno;

typedef float Notas[3];
int main() {
  
    Aluno *a = (Aluno *)malloc(sizeof(Aluno));
    Notas *b = (Notas *)malloc(sizeof(Notas));
    
    strcpy(a->nome, "Manuela");  
    a->idade = 23;
    (*b)[0] = 9.5;
    (*b)[2] = 9.0;
   
    printf("Nome: %s\n", a->nome);
    printf("Idade: %d\n", a->idade);
    printf("Nota 1: %.1f\n", (*b)[0]);
    printf("Nota 3: %.1f\n", (*b)[2]);
    free(a);
    free(b);
    return 0;
}
``` 
Este código em C define uma estrutura chamada Aluno, que contém um nome e uma idade, e um tipo Notas para armazenar três notas. Na função main, aloca memória para um aluno e um array de notas. 

O nome "Manuela" e a idade 23 são atribuídos ao aluno, e duas notas são definidas. Em seguida, o nome, a idade e as notas são exibidos. A memória alocada é liberada antes do término do programa.

***
### pointerAssigner3.c

``` 
#include <stdio.h>
#include <stdlib.h>

typedef float *PointerA;

int main() {
    float *a = (float *)malloc(sizeof(float));
    PointerA *b = (PointerA *)malloc(sizeof(PointerA));
    int **c = (int **)malloc(sizeof(int *));
    *a = 10.5; 
    *b = a;     

    printf("Valor de a: %.1f\n", *a);
    printf("Valor apontado por b (a): %.1f
``` 
Este código em C utiliza ponteiros para manipular valores. Na função main, aloca memória para um número de ponto flutuante e um ponteiro para esse número. Um ponteiro duplo para um inteiro também é alocado, mas não é utilizado. O valor 10.5 é atribuído à variável apontada por a, e b é configurado para apontar para a. O programa exibe o valor armazenado em a e b.

***
### simple02.c

``` 
#include <stdio.h>
#include <stdbool.h>  

#define x 5  // Constante

int abc;     
bool def;    
int main() {
    
    abc = 0;     
    def = false;
    printf("Valor de x: %d\n", x);
    printf("Valor de abc: %d\n", abc);
    printf("Valor de def: %s\n", def ? "true" : "false");
    return 0;
}

``` 
Este código em C demonstra o uso de constantes e variáveis. Uma constante x é definida como 5, enquanto abc e def são variáveis globais do tipo inteiro e booleano, respectivamente. Na função main, abc é inicializado como 0 e def como false. O programa exibe os valores de x, abc e def, mostrando "true" ou "false" conforme o valor de def.

***
### simple03.c

``` 
#include <stdio.h>
#include <stdbool.h>  

#define x 5
#define y 10
#define z true  // "True" em Oberon corresponde a "true" em C

int abc;     
bool def;   
int main() {
   
    abc = 0;     
    def = false; 
 
    printf("Valor de x: %d\n", x);
    printf("Valor de y: %d\n", y);
    printf("Valor de z: %s\n", z ? "true" : "false");
    printf("Valor de abc: %d\n", abc);
    printf("Valor de def: %s\n", def ? "true" : "false");

    return 0;
}
```
Este código em C define constantes e variáveis, incluindo x como 5, y como 10 e z como true. Variáveis globais abc e def são declaradas, com abc inicializada como 0 e def como false. Na função main, o programa exibe os valores de x, y, z, abc e def, mostrando "true" ou "false" conforme os valores booleanos.

***
### simple04.c

``` 
#define x 5
#define y 10
#define z (5 + 10)  // Expressão constante

int abc;    
bool def;  

int main() {
    abc = 0;    
    def = false; 
 
    printf("Valor de x: %d\n", x);
    printf("Valor de y: %d\n", y);
    printf("Valor de z: %d\n", z);
    printf("Valor de abc: %d\n", abc);
    printf("Valor de def: %s\n", def ? "true" : "false");

    return 0;
}
``` 
Este código em C define constantes e variáveis, incluindo x como 5, y como 10 e z como true. Variáveis globais abc e def são declaradas, com abc inicializada como 0 e def como false. Na função main, o programa exibe os valores de x, y, z, abc e def, mostrando "true" ou "false" conforme os valores booleanos.

***
### simple05.c

``` 
#include <stdio.h>
#include <stdbool.h>  

#define z (5 * 10)  // Expressão constante

int abc;     
bool def;    
int main() {
    abc = 0;    
    def = false; 
    printf("Valor de z: %d\n", z);
    printf("Valor de abc: %d\n", abc);
    printf("Valor de def: %s\n", def ? "true" : "false");
    return 0;
}
``` 
Este código em C define uma constante z como a expressão (5 * 10), resultando em 50. As variáveis globais abc e def são declaradas, com abc inicializada como 0 e def como false. Na função main, o programa exibe os valores de z, abc e def, mostrando "true" ou "false" conforme o valor booleano de def.


***
### simple06.c

``` 
#include <stdio.h>
#include <stdbool.h> 

#define z (5 + 10 * 3)  // Expressão com precedência matemática (multiplicação antes da soma)

int abc;    
bool def;   
int main() {
 
    abc = 0;     
    def = false; 
    printf("Valor de z: %d\n", z);
    printf("Valor de abc: %d\n", abc);
    printf("Valor de def: %s\n", def ? "true" : "false");
    return 0;
}
``` 

Este código em C define uma constante z como a expressão (5 + 10 * 3), que resulta em 35 devido à precedência das operações. As variáveis globais abc e def são declaradas, com abc inicializada como 0 e def como false. Na função main, o programa exibe os valores de z, abc e def, mostrando "true" ou "false" conforme o valor booleano de def.

***
### simple07.c

``` 
#include <stdio.h>
#include <stdbool.h> 

#define x (5 + 10 * 3)     // Multiplicação tem precedência sobre a soma
#define y (5 + 10 * 3 / 5) // Multiplicação e divisão têm precedência sobre a soma

int abc;    
bool def;   

int main() {
    abc = 0;    
    def = false; 
    printf("Valor de x: %d\n", x);
    printf("Valor de y: %d\n", y);
    printf("Valor de abc: %d\n", abc);
    printf("Valor de def: %s\n", def ? "true" : "false");

    return 0;
}
``` 
Este código em C define duas constantes: x, que representa a expressão (5 + 10 * 3) e resulta em 35, e y, que representa a expressão (5 + 10 * 3 / 5) e resulta em 25. As variáveis globais abc e def são declaradas, com abc inicializada como 0 e def como false. Na função main, o programa exibe os valores de x, y, abc e def, mostrando "true" ou "false" de acordo com o valor booleano de def.

***
### simple08.c

``` 
#include <stdio.h>
#include <stdbool.h>  

#define x false
#define y true
#define z (true && false)  // Operação lógica AND (&&) entre true e false

int abc;     
bool def;    
int main() {
    
    abc = 0;     
    def = false;
    
    printf("Valor de x: %s\n", x ? "true" : "false");
    printf("Valor de y: %s\n", y ? "true" : "false");
    printf("Valor de z: %s\n", z ? "true" : "false");
    printf("Valor de abc: %d\n", abc);
    printf("Valor de def: %s\n", def ? "true" : "false");
    return 0;
}
``` 
Este código em C define constantes booleanas x como false, y como true e z como o resultado da operação lógica true && false, que é false. As variáveis globais abc e def são declaradas, com abc inicializada como 0 e def como false. Na função main, o programa exibe os valores de x, y, z, abc e def, mostrando "true" ou "false" conforme os valores booleanos.

***
### simple09.c

``` 
#include <stdio.h>
#include <stdbool.h>  

#define z (true && false || false)  // Operações lógicas AND (&&) e OR (||)

int abc;     
bool def;    
int main() {
    abc = 0;    
    def = false; 
    printf("Valor de z: %s\n", z ? "true" : "false");
    printf("Valor de abc: %d\n", abc);
    printf("Valor de def: %s\n", def ? "true" : "false");
    return 0;
}
``` 

Este código em C define a constante z como o resultado da expressão lógica true && false || false, que avalia para false. As variáveis globais abc e def são declaradas, com abc inicializada como 0 e def como false. Na função main, o programa exibe os valores de z, abc e def, mostrando "true" ou "false" conforme os valores booleanos.

***
### simple10.c

```
#include <stdio.h>

int x;  
int main() 
{
    x = 2;  
    printf("Valor de x: %d\n", x);
    return 0;
} 

``` 
Este código em C declara uma variável global x e a inicializa com o valor 2 na função main. O programa então exibe o valor de x, que é 2.

***
### simple11.c

``` 
#include <stdio.h>

char x;  

int main() {
    x = 'a';  
    printf("Valor de x: %c\n", x);

    return 0;
}

``` 

Este código em C declara uma variável global x do tipo char e a inicializa com o caractere 'a' na função main. O programa exibe o valor de x, que é 'a'.