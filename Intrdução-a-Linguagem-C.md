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

Basicamente: **tipo** **identificadores**;

`int a;
int b;
float d;`

Podem ser declaradas em Conjunto

`int a,b; float d,erro;`

