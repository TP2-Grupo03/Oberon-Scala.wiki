Neste caso, o foco é uma declaração simples de ponteiros. Caso seja dado o código abaixo:

```
MODULE pointerDecl;

VAR
  a : POINTER TO INTEGER;
  b : POINTER TO REAL;
  c : POINTER TO CHAR;
  d : POINTER TO BOOLEAN;
  e : POINTER TO STRING;

END pointerDecl.
```

Espera-se que o código em C gerado seja semelhante ao seguinte:

```
#include <math.h>
#include <stdio.h>
#include <stdbool.h>
#include <stdlib.h>


int* a;
float* b;
char* c;
bool* d;
char** e;


int main() {}
```

Além disso, espera-se que o tradutor consiga lidar com tipos definidos pelo usuário. Como no seguinte exemplo:

```
MODULE pointerDecl;

TYPE
    aluno = RECORD
                nome: STRING;
                idade: INTEGER;
            END

    notas = ARRAY 3 OF REAL

VAR
  a : POINTER TO aluno;
  b : POINTER TO notas;

END pointerDecl.
```

E é esperado que retorne o seguinte código em C:

```
#include <math.h>
#include <stdio.h>
#include <stdbool.h>
#include <stdlib.h>

struct aluno_struct {
    int idade;
    char* nome;
};
typedef struct aluno_struct aluno;
typedef float notas[3];

aluno* a;
notas* b;


int main() {}
```

A função **declareVars** é utilizada para declarar as variáveis no programa em C. Essa função recebe uma lista de variáveis lidas do programa em Oberon, uma lista de tipos definidos pelo usuário e o tamanho da indentação. Segue a mesma abaixo:

```
def declareVars(
      variables: List[VariableDeclaration],
      userTypes: List[UserDefinedType],
      localIndent: Int
  ): Doc = {

    var basicVariablesDoc = empty
    for (varType <- List(IntegerType, RealType, BooleanType, StringType)) {
      val variablesOfType = variables
        .filter(_.variableType == varType)
        .map(variable => variable.name)
      if (variablesOfType.nonEmpty) {
        val CVarType = getCType(varType, userTypes)
        val varNames = variablesOfType.mkString(", ")
        val newDeclarationLine = textln(localIndent, s"$CVarType $varNames;")
        basicVariablesDoc = basicVariablesDoc + newDeclarationLine
      }
    }

    var userVariablesDoc = empty

    for (variable <- variables) {
      variable.variableType match {
        case ReferenceToUserDefinedType(userTypeName) =>
          userVariablesDoc += textln(
            localIndent,
            s"$userTypeName ${variable.name};"
          )

        case ArrayType(length, innerType) =>
          val variableType: String = getCType(innerType, userTypes)
          userVariablesDoc += textln(
            localIndent,
            s"$variableType ${variable.name}[$length];"
          )

        case PointerType(t) =>
          val pointerVariableType: String = getPointerType(t, userTypes)
          userVariablesDoc += textln(
            localIndent,
            s"$pointerVariableType ${variable.name};"
          )

        case _ => ()
      }
    }

    basicVariablesDoc + userVariablesDoc
  }
```

A lógica dessa função começa analisando os tipos nativos da linguagem C. Um filtro e um mapeamento são realizados na lista de variáveis para traduzir os tipos para os nativos do C. Se uma variável não estiver entre esses tipos nativos, a função explora outros tipos, como arrays, até chegar aos ponteiros.

A implementação é similar a funções anteriores, com a utilização de uma função auxiliar chamada **getPointerType**. Essa função realiza um "pattern match" para identificar o tipo de ponteiro e relacioná-lo aos tipos definidos pelo usuário, além de tratar dos ponteiros para tipos nativos.

```
def getPointerType(pointerType: Type, userTypes: List[UserDefinedType]): String = {
    pointerType match {
      case IntegerType   => "int*"
      case BooleanType   => "bool*"
      case CharacterType => "char*"
      case RealType      => "float*"
      case StringType    => "char**"

      case ReferenceToUserDefinedType(name) =>
        val userType = stringToType(name, userTypes)
        userType match {
          case RecordType(_) => s"${name}*"
          case ArrayType(_, _)  => s"${name}*" 
          case _ =>
              throw new Exception("Non-exaustive match in case statement.")
        }

      case _ => throw new Exception("Non-supported pointer type.")
    }
  }
```

A lógica é semelhante à função **getCtype**, que auxilia na declaração dos ponteiros.

```
 def getCType(variableType: Type, userTypes: List[UserDefinedType]): String = {
    variableType match {
      case IntegerType    => "int"
      case BooleanType    => "bool"
      case CharacterType  => "char"
      case RealType       => "float"
      case StringType     => "char*"

      case ReferenceToUserDefinedType(name) =>
        val userType = stringToType(name, userTypes)
        userType match {
          case RecordType(_) => s"$name"
          case _ =>
            throw new Exception("Non-exhaustive match in case statement.")
        }
      case _ => throw new Exception("Non-exhaustive match in case statement.")
    }
  }
```

Para utilizar os ponteiros no código em C, é necessário importar uma biblioteca que fornece as funções malloc e free. Essas funções são utilizadas para alocar e liberar memória dinamicamente. No programa correspondente, em Oberon apenas a alocação de memória é necessária, enquanto a liberação não. Como no código abaixo:

```
MODULE PointerNewStatement;

VAR
   x, y: INTEGER;
   p : POINTER TO INTEGER;


BEGIN
  NEW(p);
  p^ := 10;
  x := 100;
  y := 1000
END

END  PointerNewStatement.

```

Que gera:

```
#include <math.h>
#include <stdio.h>
#include <stdbool.h>
#include <stdlib.h>


int x, y;
int* p;


int main() {
    p = (int*)malloc(sizeof(int));
    *p = 10;
    x = 100;
    y = 1000;

    free(p);
}
```


O processo de tradução do código envolve várias etapas. Inicialmente, todas as bibliotecas são traduzidas, seguidas pelas funções, até que se chegue aos comandos que representam o corpo do programa. Para alocar memória em C, é necessário realizar um "typecasting" para garantir que a memória alocada seja atribuída corretamente ao ponteiro.

O tipo da variável é encontrado pelo seu nome, utilizando uma função de busca. Após encontrar o tipo, é realizado um "match" para traduzir, e os nomes dos ponteiros alocados são armazenados em uma fila para que possam ser liberados posteriormente.

A alocação de memória e a liberação dessa memória são implementadas no final do programa, antes do encerramento da função principal. Com isso, a funcionalidade dos ponteiros é traduzida, permitindo tanto a alocação quanto a liberação de memória.

A mesma lógica se aplica quando o usuário define tipos. A implementação permite realizar operações com os ponteiros, garantindo que a tradução funcione corretamente. Como no exemplo:

```
MODULE PointerUserTypeModule;

TYPE
    myType = RECORD
        size : INTEGER;
        active : BOOLEAN;
    END

VAR
    p : POINTER TO myType;
    x : myType;

BEGIN
    NEW(p);
    x.size := 10;
    x.active := True;
    p^ := x
END

END PointerUserTypeModule.
```

Que deve gerar esta saida:

```
#include <math.h>
#include <stdio.h>
#include <stdbool.h>
#include <stdlib.h>

struct myType_struct {
    int size;
    bool active;
};
typedef struct myType_struct myType;

myType* p;
myType x;


int main() {
    p = (myType*)malloc(sizeof(myType));
    x.size = 10;
    x.active = true;
    *p = x;

    free(p);
}

```

Após a execução dos testes, todos foram bem-sucedidos.