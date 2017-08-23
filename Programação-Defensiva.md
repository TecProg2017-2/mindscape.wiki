
## Estilo e Design

Coisas simples aumentam a clareza e evitam que erros passem.
* Identação
* Nomes de variáveis e funções
* Comentários

A melhor documentação é uma estrutura limpa.


## Use estruturas de dados seguras
Ou use de forma segura estruturas de dados inseguras.
Um exemplo típico é o buffer overrun:

``` C++
char *copy(const char *source)
{
     char *buffer = new char[10];
     strcpy(buffer, source);
     return buffer;
}
```

## Verifique todos os valores de retorno

* Se for um erro, TEM que ser tratado.
* Comportamento imprevisível.
* Lembre que algumas funções retornam o erro por outras formas – em C, errno.
* Trate exceções no nível apropriado.

## Manipule recursos com cuidado
* Libere recursos preciosos assim que possível.
* Memória, thread locks, arquivos.
* Não confie no SO para isso. Nem no Garbage Collector!
* Você ainda precisa pensar! Verifique referências cíclicas ou referências ainda ativas sem motivo.

## Inicialize todas as variáveis ao declarar

* Deixe claro a intenção. O código evolui e vira um problema depois.
* C e C++ geram valores diferentes cada vez que roda.
* Declarar, inicializar depois e utilizar depois ainda abre janelas para erros.


## Declare variáveis o mais tarde possível

* Mais perto do uso, mais claro, escopo restrito.
* Não reutilize o mesmo nome de variáveis auxiliares.
* Deixe para o compilador resolver os problemas de eficiência.

## Use um sistema de logging

* Não retire logging de diagnóstico quando um código ficar pronto.
* Isso pode ajudar quando vc tiver que ver o código novamente.
* Use um sistema para ligar/desligar os loggings em tempo de execução ou compilação.

## Faça conversão de tipos com cuidado

* Você está passando por cima da verificação do compilador!
* Pode perder precisão ou disparar exceptions. Você deve conhecer bem os tipos envolvidos.
* Pode funcionar em uma plataforma, mas não em todas.

## Comportamento Default

* Em ifs, switches... Se não há nada a fazer, deixe explícito em um comentário.
* Se o default é falhar, deixe claro.
 
## Siga o idioma da linguagem

* Escreva como a maioria dos desenvolvedores escrevem naquela linguagem.
* Evite invencões.
* Exemplo: Exceptions em Java utilizadas como um break.

## Verifique os limites numéricos

* Cuidado com overflows e underflows.
* Cuidado com precisão e tipos signed/unsigned.
* Cuidado com as operações.

## Use constantes

* Transforme tudo em constantes se for possível.
* É mais claro para ler, para entender e para fazer manutenção.
* Evita o uso de números “mágicos”.

## Assert








