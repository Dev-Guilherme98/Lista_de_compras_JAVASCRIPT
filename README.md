# Lista de compras JAVASCRIPT

Comecei declarando uma variável global chamada buyList, que armazena a lista de compras. Após isso, declarei três funções: addItem(), removeItem() e viewList(). Em seguida, fiz as chamadas das funções para testar o programa. Organizei o código em 5 seções:

Seção 1: declaração da lista de compras: utilizei a palavra-chave let para declarar a variável buyList, que recebe um vetor (array) vazio ([]). Ela é declarada fora das funções, por isso pode ser acessada e modificada por todas elas.

Seção 2: declaração da função addItem(item), que recebe um parâmetro, o nome do item a ser adicionado. O método push() insere esse item no final do vetor buyList, e o comando console.log() com template string (textos entre crases, com ${} para inserir o valor da variável) exibe uma mensagem confirmando a adição.

Seção 3: declaração da função removeItem(item), que recebe um parâmetro, o nome do item a ser removido:

Primeiro, o método indexOf() procura o item no vetor e retorna a posição dele, que é armazenada na constante index. Se o item não existir, o método retorna -1;
Se index for diferente de -1 (!==), o item está na lista. Nesse caso, o método splice(index, 1) remove 1 elemento a partir dessa posição, e uma mensagem de confirmação da remoção é exibida;
Caso contrário (else), o item não está na lista, e é exibida uma mensagem informando isso.

Seção 4: declaração da função viewList(), que não recebe parâmetros e exibe o conteúdo da lista:

Se buyList.length for igual a 0 (===), a lista está vazia e é exibida a mensagem "The grocery list is empty.";
Caso contrário (else), é exibido o título "Grocery List:" e o método forEach() percorre o vetor, entregando a cada repetição o item e sua posição (index). Como as posições começam em 0, utilizei index + 1 para numerar a lista a partir do 1.

Seção 5: chamadas das funções: as funções só são executadas quando chamadas, então essa seção simula o uso do programa, na seguinte ordem:

viewList() exibe a lista vazia;
addItem() é chamada três vezes, adicionando "Milk", "Bread" e "Eggs";
viewList() exibe a lista com os três itens;
removeItem("Bread") remove o pão da lista;
viewList() exibe a lista atualizada, com dois itens;
removeItem("Cheese") tenta remover um item que não existe, exibindo a mensagem de que ele não está na lista.
