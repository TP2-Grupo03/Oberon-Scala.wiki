Espera-se que um programa como o seguinte:

```
MODULE pa;

VAR
    an, d, n, z, pa : INTEGER;

BEGIN
    an := 2;
    d := 3;
    z := 5;
    n := 1;
    REPEAT
        pa := an + (n - 1) * d;
        write(pa);
        INC(n)
    UNTIL (n <= z)

END

END pa.
```
Que é de uma Progressão Aritmética (PA).

O resultado final deve ser um programa em C, que também preserve os parênteses, respeitando a ordem de precedência dos operadores, como no codigo abaixo:

```
#include <math.h>
#include <stdio.h>
#include <stdbool.h>
#include <stdlib.h>


int an, d, n, z, pa;


int main() {
    an = 2;
    d = 3;
    z = 5;
    n = 1;
    while (true) {
        pa = an + (n - 1) * d;
        printf("%d\n", pa);
        n = n + 1;
        if (n <= z) {
            break;
        }
    }
}
```

Um problema comum, no entanto, os parênteses não são diretamente representados na AST (Abstract Syntax Tree). Por exemplo, considere a expressão abaixo:

![ok](https://i.imgur.com/RWkobcd.jpeg)

No primeiro caso a expressão leva em conta a ordem de precedência natural, a multiplicação seria executada antes da adição. Para refletir isso corretamente na AST, os nós precisam ser reorganizados. É necessário ajustar a árvore para que os nós da adição apareçam mais abaixo, pois, na execução, quanto mais baixo o nó na árvore, mais cedo a operação será realizada.

Após essa reorganização, a multiplicação, que antes era executada primeiro, passa a ser a última operação a ser realizada (segundo caso). A sub-árvore correspondente à adição será processada antes da multiplicação.

Agora, para tratar esse comportamento, analisamos a AST e buscamos uma maneira de identificar os pontos corretos para inserir parênteses. Para isso, é necessário modificar a função responsável pela geração das expressões, que, neste caso, é a função GXP. A estratégia para essa função é a seguinte:

Com a documentação de C para inspiração, onde as operações são numeradas de acordo com a sua precedência. A ordem de precedência é decrescente, ou seja, expressões com numeração menor têm prioridade sobre aquelas com numeração maior, como na tabela abaixo:

**C Operator Precedence**

<table>
    <thead>
        <tr>
            <th>Precedence</th>
            <th>Operator</th>
            <th>Description</th>
            <th>Associativity</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>1</td>
            <td>
                ++ -- <br>
                () <br>
                [] <br>
                . <br>
                -> <br>
                (type){list}
            </td>
            <td>
                Suffix/postfix increment and decrement <br>
                Function call <br>
                Array subscripting <br>
                Structure and union member access <br>
                Structure and union member access through pointer <br>
                Compound literal (C99)
            </td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>2</td>
            <td>
                ++ -- <br>
                + - <br>
                ! ~ <br>
                (type) <br>
                * <br>
                & <br>
                sizeof <br>
                _Alignof
            </td>
            <td>
                Prefix increment and decrement <br>
                Unary plus and minus <br>
                Logical NOT and bitwise NOT <br>
                Cast <br>
                Indirection (dereference) <br>
                Address-of <br>
                Size-of <br>
                Alignment requirement (C11)
            </td>
            <td>Right-to-left</td>
        </tr>
        <tr>
            <td>3</td>
            <td>* / %</td>
            <td>Multiplication, division, and remainder</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>4</td>
            <td>+ -</td>
            <td>Addition and subtraction</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>5</td>
            <td>&lt;&lt; &gt;&gt;</td>
            <td>Bitwise left shift and right shift</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>6</td>
            <td>&lt; &lt;= <br>&gt; &gt;=</td>
            <td>
                For relational operators &lt; and &lt;= respectively <br>
                For relational operators &gt; and &gt;= respectively
            </td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>7</td>
            <td>== !=</td>
            <td>For relational = and != respectively</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>8</td>
            <td>&</td>
            <td>Bitwise AND</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>9</td>
            <td>^</td>
            <td>Bitwise XOR (exclusive or)</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>10</td>
            <td>|</td>
            <td>Bitwise OR (inclusive or)</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>11</td>
            <td>&&</td>
            <td>Logical AND</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>12</td>
            <td>||</td>
            <td>Logical OR</td>
            <td>Left-to-right</td>
        </tr>
        <tr>
            <td>13</td>
            <td>?:</td>
            <td>Ternary conditional</td>
            <td>Right-to-left</td>
        </tr>
        <tr>
            <td>14</td>
            <td>= <br> *= /= += -= <br> &= ^= |= <br> <<= >>=</td>
            <td>
                Simple assignment <br>
                Assignment by sum and difference <br>
                Assignment by product, quotient, and remainder <br>
                Assignment by bitwise left shift and right shift
            </td>
            <td>Right-to-left</td>
        </tr>
        <tr>
            <td>15</td>
            <td>,</td>
            <td>Comma</td>
            <td>Left-to-right</td>
        </tr>
    </tbody>
</table>

Aplicando a lógica semelhante para determinar a precedência das operações no nosso sistema. Definiremos uma função que atribui um valor de precedência a cada operação. O caso base, por exemplo, envolve variáveis, constantes ou chamadas de função, que terão a prioridade máxima.

Em outros casos, a função verifica a ordem de prioridade entre as operações nativas. Abaixo está a ordem esperada de precedência:

O operador NOT tem a maior precedência.
Em seguida, vêm as operações de multiplicação, divisão e módulo.
Posteriormente, adição e subtração.
E por fim, as operações lógicas, como AND e OR.
A documentação de C que usamos como base segue uma estrutura semelhante.

Ao atribuir os números de precedência, será possível analisar a AST e determinar onde os parênteses devem ser inseridos. Para isso, verificaremos a precedência do operador atual e compararemos com as expressões à esquerda e à direita. Se uma dessas expressões tiver um valor de precedência maior, um parêntese será necessário.

A função responsável por essa análise obtém a numeração do nó raiz (pai) e compara com o nó atual. Se a numeração for maior, os parênteses são inseridos; caso contrário, a expressão é mantida sem parênteses, respeitando a ordem natural.

Após essa análise para todas as operações, podemos gerar o código final respeitando a ordem de precedência. Isso vale também para operações lógicas, onde esperamos que os parênteses sejam corretamente representados, como no seguinte exemplo:

```
MODULE logic;

VAR
    numero : INTEGER;
BEGIN
 numero := 11;
 IF (numero >= 10 && numero <= 20 && (numero = 5  || numero = 10))
 THEN
    write(1)
 ELSIF (~ (numero = 5 || numero = 10))
 THEN 
    write(0)
 END
END

END logic.
```

Onde o código gerado deve ser semelhante a esse:

```
#include <math.h>
#include <stdio.h>
#include <stdbool.h>
#include <stdlib.h>


int numero;


int main() {
    numero = 11;
    if (numero >= 10 && numero <= 20 && (numero == 5 || numero == 10)) {
        printf("%d\n", 1);
    } else {
        if (!(numero == 5 || numero == 10)) {
            printf("%d\n", 0);
        }
    }
}
```

Por fim, ao executar os testes, verificamos se o programa gerado em C mantém a tradução correta dos parênteses. E com isso todos os testes atuais passaram, indicando que a tradução dos parênteses está funcionando conforme o esperado.
