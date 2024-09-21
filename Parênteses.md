# Parênteses
## Histórico de Versões

<table>
    <thead>
        <th style="width: 25%;">
            Precedence
        </th>
        <th style="width: 25%;">
            Operator
        </th>
        <th style="width: 25%;">
            Description
        </th>
        <th style="width: 25%;">
            Associativity
        </th>
    </thead>
    <tbody>
        <tr>
            <td>
                1
            </td>
            <td>
                ++ --; <br>
                (); <br>
                []; <br>
                .; <br>
                ->; <br>
                (type){list}; <br>
            </td>
            <td>
- Refatoração na tradução do CCodeGen.scala; <br>
- Correção de bugs (break e indentação); <br>
- Otimização de código; <br>
- Alteração na utilização das listas (lista[0] -> lista.head); <br>
- Refatoração de 18 testes afetados por bugs no CCodeGen.scala; <br>
- Corrigida a formatação de código em C. <br>
            </td>
            <td>
                Gabriel Nascimento (190107111) <br> Lucas de Melo Rodrigues de Barros (180022539) </td>
        </tr>
        <tr>
            <td>
                22/09/2024
            </td>
            <td>
                2.0
            </td>
            <td>
- Revisando a tradução de 'for statements' e resolvendo os testes 'pgNormal' e 'pgNew'; <br> 
- Revisando a tradução de parênteses e resolvendo o teste de progressão aritmética; <br> 
- Implementando a atribuição de ponteiros; <br> 
- Implementando a tradução de funções lambda; <br> 
- Adicionando códigos em C para testes (alguns testes não possuem o código em C para comparação). <br> 
            </td>
            <td>
                Lurian Correia Lima (222005395) <br> Marcus Emanuel Carvalho Tenedini de Freitas (222025960) <br> Laryssa de Oliveira Ferreira (222005386) <br> João Davi Ribeiro Tavares Leite (222001322) <br> Tiago Cabral de Faria (160146712) <br> Victor de Andrade (222001378)
            </td>
    </tbody>
</table>