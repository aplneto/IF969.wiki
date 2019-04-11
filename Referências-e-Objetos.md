# Orientação a Objetos I

## Apontadores, Memória e Referências

Criar uma variável, especialmente em Python, é um processo bastante simples. Basta escolher o nome da sua variável e atribuir a ela o valor desejado. Por exemplo:

```Python3
singer = "Lana del Rey"
```
O procedimento acima resultou na inicialização de uma variável do tipo `str` cujo valor é `"Lana del Rey"`. Esse valor é armazenado na memória RAM do computador e a variável `singer` é uma referência ou apontador para o endereço de memória que armazena esse valor.

## Objetos em Python

Em Python, TUDO É OBJETO. Strings, inteiros, floats, listas, dicionários... todas as estruturas de dados nativas de Python se comportam como objetos e possuem métodos e atributos associados. Uma vez dito isso, é fácil entender o funcionamento de referências em Python.

Os objetos nativos de Python são de dois tipos:

## Imutáveis

Os objetos imutáveis, como o próprio nome sugere, não podem ser modificados. As operações e métodos destes objetos costumam retornar novas objetos do mesmo tipo (ou de tipos diferentes), mas não modificam o valor da variável em que o objeto está armazenado.
Veja como exemplo o comportamento do método `upper()` da classe `str`.

```python3

singer = "lana del rey"
print(singer.upper())
```

O procedimento acima deve resultar no seguinte output:
```
>> LANA DEL REY
```

Note que, no entanto, o valor da variável singer permanece inalterado. Isto é, o método `upper()` criou um novo objeto do tipo `str`, mas não alterou o valor do objeto existente.

O comportamento dos objetos imutáveis fica ainda mais claro quando se trata de números inteiro, `int` e caracteres (strings de tamanho 1). Estes objetos são previamente inicializados e armazenados na memória, assim atribuir uma variável a um desses valores significa fazer a variável apontar para um endereço certo na memória. Duas variáveis com o mesmo valor, nesse caso, apontam para o mesmo endereço na memória. Você pode conferir usando a função `id`.

```python3
num = 1
numero = 1

id(num) == id(numero)
id(1) == id(num)
```
```
>> True
>> True
```
A função id retorna a identidade do objeto, e por identidade entenda como posição na memória RAM.
Os objetos imutáveis são `bool`, `int`, `float`, `tuple`, `str`, `frozenset` e `bytes`.

## Mutáveis

Os objetos mutáveis, por outro lado, são objetos cujo valor na memória RAM pode ser alterado. Embora esses objetos possuam métodos que podem retornar novos objetos do mesmo tipo que eles, eles possuem, também, métodos para alterarem seu valor interno.
Veja as listas por exemplo. Ao usar o método `append` o valor interno na memória é alterado.

```python3
psy = []
latino = psy
psy.append("Gangnam Style")
print(latino[0])
```

O código acima deve gerar o seguinte resultado:

```
>> Gangnam Style
```

Isso acontece pois tanto a variável `psy` quanto a variável `latino` estão apontando para o mesmo objeto do tipo `list`, que foi inicializado com o construtor `[]`. A inicialização das variáveis é equivalente.

```python3
psy = latino = []
```
No código acima, as variáveis estariam apontado para a mesma lista.

Por padrão, todos os objetos criados pelo usuário são mutáveis, mas é possível, com alguns artifícios na implementação de uma classe, simular imutabilidade. Além desses, objetos do tipo `list`, `dict` e `set` também são objetos mutáveis.