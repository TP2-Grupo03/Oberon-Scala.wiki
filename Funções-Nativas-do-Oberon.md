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
