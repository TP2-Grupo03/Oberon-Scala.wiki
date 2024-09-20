<h2>CCodeGen</h2>

<h4>Tradução em Linguagem C</h4>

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

No caso de variáveis tipo _float_ em C, faz-se necessário a realização de um "typecasting" para tranformar uma variável do tipo _int_ para o tipo _float_. Podemos verificar essa questão no exemplo abaixo:


```sh
MODULE FLTTest;

VAR
  x : INTEGER;
  y : REAL;
  z : REAL;
  w : INTEGER;

BEGIN
  w := 2;
  x := -8;
  y := FLT(x);
  z := FLT(w)
END
END FLTTest.
```

Realizando o "typecasting" em C:


```sh
#include <math.h>
#include <stdio.h>
#include <stdbool.h>

int x, w;
float y, z;

int main() {
    w = 2;
    x = -8;
    y = (float)x; //typecasting
    z = (float)w; //typecasting
}
```