<h2>Tradução em Linguagem C<h2>

A tradução para a Linguagem C é bem direta! Basta irmos na função que gera as expressões:

```sh
def genExp(exp: Expression): String = {...}
```

Script: _CCodeGenerator.scala_

Depois, adicionar os _cases_ a serem implementados.

*Observações:* algumas funções nativas do Oberon (como CEIL, POW, etc) necessitam da diretiva _math.h_ em C. Dessa forma, será necessário incluí-la na Linguagem C.

```sh
#include <math.h>
```

Como exemplo, abaixo temos uma função que retorna o valor absoluto de um número em Oberon e, na sequência, sua tradução em C:

```sh
MODULE ABSTest;

VAR
  x : INTEGER;
  y : INTEGER;
  z : INTEGER;

BEGIN
  x := -10;
  y := ABS(x);
  z := ABS(y)
END
END ABSTest.
```

Descrição: _Teste em Oberon de uma função que retorna o valor absoluto de um número_

```sh
#include <math.h>
#include <stdio.h>
#include <stdbool.h>

int x, y, z;

int main() {
    x = -10;
    y = abs(x);
    z = abs(y);
}
```

Descrição: _Tradução em C que retorna o valor absoluto de um número_