## C é uma linguagem de propósito geral (general-purpose programming language)

Não é especializada para nenhum tipo de aplicação específica
É uma linguagem pequena (muitas funcionalidades são construídas através de
bibliotecas de funções)
É uma linguagem próxima ao que se considera como “linguagem de baixo nível
Ela reflete, parcialmente, em sua estrutura o modo como computadores operam

### Palavras reservadas ANSI C (C89 e C99)
|   auto   |  break |     case     |      char      |   const  | continue |
|:--------:|:------:|:------------:|:--------------:|:--------:|:--------:|
|  default |   do   |    double    |      else      |   enum   |  extern  |
|   float  |   for  |     goto     |       if       |    int   |   long   |
| register | return |     short    |     signed     |  sizeof  |  static  |
|  struct  | switch |    typedef   |      union     | unsigned |     v    |
| volatile |  while | inline (C99) | restrict (C99) |          |          |

### Declaração de Variáveis

Basicamente: **tipo** **identificadores**; ou **tipo** **identificador** = **valor**;

`int a;
int b;
float d;`

Podem ser declaradas em Conjunto

`int a,b; float d,erro;`

### Tipos de Operadores

* Aritméticos:
-Soma: + 

-Subtração: -

-Multiplicação: *

-Divisão: /

-Módulo: %

* Atribuição:

=  += , -= , *= , /= , %=
> var = var **operador** expression **=** var **operador**= expression

* Incremento: ++ 

* Decremento: --

* Relacionais:

-Menor que: <

-Menor Igual que: <=

-Igual: ==

-Maior Igual que: >=

-Maior que: >

-Diferente: !-

* Lógicos:

-E: ||

-OU: &&

### Conversão de Tipo:

A conversão de tipo é automática na avaliação de uma expressão

A conversão de tipo pode ser requisitada explicitamente
 `int x = 0.5f;` logo x = 0

### Entrada/Saída

Não existem comandos da linguagem para entrada e saída
A entrada e saída são feitas via funções definidas na biblioteca stdio.h
As funções de entrada e saída são respectivamente: scanf e printf
scanf e printf permitem entrada e saída de dados formatados

* Função “printf”:
Possibilita a saída de valores segundo um determinado formato

printf (formato, lista de constantes/variáveis/expressões...);

OBS.: Formatador “%width.precision<>”:

> width indica número mínimo de caracteres e precision a precisão em casas decima


| %c |                             especifica um **char**                            |
|:--:|:-----------------------------------------------------------------------------:|
| %d |                             especifica um **int**                             |
| %u |                       forespecifica um **unsigned int**                       |
| %f |                    especifica um **double** (ou **float**)                    |
| %e |         especifica um **double** (ou **float**) no formato científico         |
| %g | especifica um **double** (ou **float**) no formato mais apropriado (%f ou %e) |
| %s | especifica uma cadeia de caracteres                                           |

* Função “scanf”:
Permite a captura de valores via console

scanf (formato, lista de endereços das variáveis...);