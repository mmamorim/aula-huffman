# Algoritmo de Huffman em JavaScript

## 1. O que é compressão de dados?

Compressão de dados é o processo de representar uma informação usando menos espaço.

Existem dois tipos principais:

- compressão com perda;
- compressão sem perda.

O algoritmo de Huffman é um algoritmo de compressão sem perda, ou seja, o texto original pode ser recuperado exatamente após a descompressão.

---

## 2. Ideia principal do algoritmo de Huffman

O algoritmo de Huffman usa uma ideia simples:

> caracteres que aparecem mais vezes no texto recebem códigos menores; caracteres que aparecem menos vezes recebem códigos maiores.

Por exemplo, no texto:

~~~text
AAAAABBC
~~~

As frequências são:

| Caractere | Frequência |
| --------- | ---------: |
| A         |          5 |
| B         |          2 |
| C         |          1 |

Um possível código seria:

| Caractere | Código |
| --------- | ------ |
| A         | 0      |
| B         | 10     |
| C         | 11     |


Assim, o texto: AAAAABBC
poderia ser representado como: 00000101011

---

## Por que isso comprime?

Em uma codificação comum, cada caractere costuma ocupar uma quantidade fixa de bits.

No Huffman, os códigos têm tamanhos diferentes.

Exemplo:

| Caractere | Frequência | Código |
| --------- | ---------: | ------ |
| A         |       alta | curto  |
| B         |      média | médio  |
| C         |      baixa | maior  |

Isso faz com que o texto final use menos bits no total.

## Árvore de Huffman

O algoritmo constrói uma árvore binária.

Cada caractere começa como um nó da árvore.

Depois, o algoritmo repete o seguinte processo:

1. pega os dois nós com menor frequência;
2. junta os dois em um novo nó;
3. a frequência do novo nó é a soma das frequências dos dois;
4. coloca o novo nó de volta na lista;
5. repete até sobrar apenas um nó.

Esse nó final é a raiz da árvore de Huffman.

### Exemplo de construção

Texto: ABBCCCDDDD

Frequências:

| Caractere | Frequência |
| --------- | ---------: |
| A         |          1 |
| B         |          2 |
| C         |          3 |
| D         |          4 |

O algoritmo junta primeiro os menores:

A(1) + B(2) = AB(3)

Depois:

C(3) + AB(3) = ABC(6)

Depois:

D(4) + ABC(6) = ABCD(10)

A árvore final gera códigos diferentes para cada caractere.

Códigos prefix-free

Uma característica importante do Huffman é que seus códigos são livres de prefixo.

Isso significa que nenhum código é o início de outro código.

Exemplo válido:

A = 0
B = 10
C = 11

O código de A é 0, mas nenhum outro código começa com 0.

Isso permite decodificar sem separadores.

Exemplo:

01011

Pode ser lido como:

0 | 10 | 11
A | B  | C

---

## Implementação em JavaScript

### Classe do nó da árvore

~~~js
class NoHuffman {
  constructor(caractere, frequencia, esquerda = null, direita = null) {
    this.caractere = caractere;
    this.frequencia = frequencia;
    this.esquerda = esquerda;
    this.direita = direita;
  }
}
~~~

Cada nó pode representar:

* um caractere;
* ou a junção de dois nós.

### Contando frequências

~~~js
function contarFrequencias(texto) {
  const frequencias = {};

  for (const caractere of texto) {
    frequencias[caractere] = (frequencias[caractere] || 0) + 1;
  }

  return frequencias;
}
~~~

Exemplo:

~~~js
const texto = "banana";
console.log(contarFrequencias(texto));
~~~

Saída:

~~~js
{
  b: 1,
  a: 3,
  n: 2
}
~~~

---

### Construindo a árvore

~~~js
function construirArvore(frequencias) {
  let fila = [];

  for (const caractere in frequencias) {
    fila.push(new NoHuffman(caractere, frequencias[caractere]));
  }

  while (fila.length > 1) {
    fila.sort((a, b) => a.frequencia - b.frequencia);

    const esquerda = fila.shift();
    const direita = fila.shift();

    const novoNo = new NoHuffman(
      null,
      esquerda.frequencia + direita.frequencia,
      esquerda,
      direita
    );

    fila.push(novoNo);
  }

  return fila[0];
}
~~~

Observação: esta implementação usa sort para simplificar. Em versões mais eficientes, usa-se uma fila de prioridade.

### Gerando os códigos

~~~js
function gerarCodigos(no, caminho = "", codigos = {}) {
  if (!no) return codigos;

  if (no.caractere !== null) {
    codigos[no.caractere] = caminho;
  }

  gerarCodigos(no.esquerda, caminho + "0", codigos);
  gerarCodigos(no.direita, caminho + "1", codigos);

  return codigos;
}
~~~

A regra usada é:

* esquerda recebe 0;
* direita recebe 1.

### Compactando o texto

~~~js
function compactar(texto, codigos) {
  let resultado = "";

  for (const caractere of texto) {
    resultado += codigos[caractere];
  }

  return resultado;
}
~~~

Exemplo:

~~~js
const texto = "banana";

const frequencias = contarFrequencias(texto);
const arvore = construirArvore(frequencias);
const codigos = gerarCodigos(arvore);
const textoCompactado = compactar(texto, codigos);

console.log(codigos);
console.log(textoCompactado);
~~~

### Descompactando o texto

~~~js
function descompactar(bits, arvore) {
  let resultado = "";
  let noAtual = arvore;

  for (const bit of bits) {
    if (bit === "0") {
      noAtual = noAtual.esquerda;
    } else {
      noAtual = noAtual.direita;
    }

    if (noAtual.caractere !== null) {
      resultado += noAtual.caractere;
      noAtual = arvore;
    }
  }

  return resultado;
}
~~~

## Código completo

~~~js
class NoHuffman {
  constructor(caractere, frequencia, esquerda = null, direita = null) {
    this.caractere = caractere;
    this.frequencia = frequencia;
    this.esquerda = esquerda;
    this.direita = direita;
  }
}

function contarFrequencias(texto) {
  const frequencias = {};

  for (const caractere of texto) {
    frequencias[caractere] = (frequencias[caractere] || 0) + 1;
  }

  return frequencias;
}

function construirArvore(frequencias) {
  let fila = [];

  for (const caractere in frequencias) {
    fila.push(new NoHuffman(caractere, frequencias[caractere]));
  }

  while (fila.length > 1) {
    fila.sort((a, b) => a.frequencia - b.frequencia);

    const esquerda = fila.shift();
    const direita = fila.shift();

    const novoNo = new NoHuffman(
      null,
      esquerda.frequencia + direita.frequencia,
      esquerda,
      direita
    );

    fila.push(novoNo);
  }

  return fila[0];
}

function gerarCodigos(no, caminho = "", codigos = {}) {
  if (!no) return codigos;

  if (no.caractere !== null) {
    codigos[no.caractere] = caminho || "0";
  }

  gerarCodigos(no.esquerda, caminho + "0", codigos);
  gerarCodigos(no.direita, caminho + "1", codigos);

  return codigos;
}

function compactar(texto, codigos) {
  let resultado = "";

  for (const caractere of texto) {
    resultado += codigos[caractere];
  }

  return resultado;
}

function descompactar(bits, arvore) {
  let resultado = "";
  let noAtual = arvore;

  for (const bit of bits) {
    noAtual = bit === "0" ? noAtual.esquerda : noAtual.direita;

    if (noAtual.caractere !== null) {
      resultado += noAtual.caractere;
      noAtual = arvore;
    }
  }

  return resultado;
}

const texto = "banana";

const frequencias = contarFrequencias(texto);
const arvore = construirArvore(frequencias);
const codigos = gerarCodigos(arvore);
const compactado = compactar(texto, codigos);
const descompactado = descompactar(compactado, arvore);

console.log("Texto original:", texto);
console.log("Frequências:", frequencias);
console.log("Códigos:", codigos);
console.log("Compactado:", compactado);
console.log("Descompactado:", descompactado);
~~~

---

## Observações importantes

Esta implementação é didática.

Ela mostra o funcionamento lógico do algoritmo, mas ainda não gera um arquivo binário real.

O resultado compactado aparece como texto contendo 0 e 1, por exemplo:

101100111

Na prática, esses bits deveriam ser armazenados de forma binária para a compressão ser realmente eficiente.

Se armazenarmos cada 0 e 1 como caractere de texto, podemos acabar usando mais espaço do que o texto original.

## Limitações da implementação

Esta versão:

* não usa fila de prioridade;
* não grava arquivo binário;
* não salva a árvore junto com o arquivo compactado;
* é voltada para fins didáticos.

Para descompactar corretamente, é necessário ter:

* o texto compactado;
* a árvore de Huffman;
* ou a tabela de códigos.

---

## Atividade sugerida

Implemente uma página HTML com JavaScript que permita:

1. digitar um texto;
2. contar as frequências dos caracteres;
3. exibir a tabela de códigos;
4. mostrar o texto compactado;
5. descompactar o texto novamente.

---

## Questões para discussão

1. Por que caracteres mais frequentes recebem códigos menores?
2. Por que os códigos de Huffman não precisam de separadores?
3. O que acontece se todos os caracteres tiverem frequências parecidas?
4. Por que a saída em 0 e 1 como texto não representa compressão real?
5. O que seria necessário para salvar o resultado em um arquivo binário?