Uma **Linked List** (lista encadeada) é uma **estrutura de dados linear** que organiza elementos em sequência, mas **não utiliza posições contíguas de memória** como os arrays. Em vez disso, cada elemento (chamado **nó**) contém:

1. O **dado** (informação que queremos armazenar).
    
2. Um **ponteiro (ou referência)** para o próximo nó da lista.
    

Isso cria uma cadeia de elementos conectados, daí o termo “encadeada”.

```
[10 | next] -> [20 | next] -> [30 | null]
```

Exemplo em C:

```#include <stdio.h>
#include <stdlib.h>

struct Node {
    int valor;
    struct Node* next;
};

int main() {
    // Criação dos nós
    struct Node* n1 = malloc(sizeof(struct Node));
    struct Node* n2 = malloc(sizeof(struct Node));
    struct Node* n3 = malloc(sizeof(struct Node));

    // Valores
    n1->valor = 10;
    n2->valor = 20;
    n3->valor = 30;

    // Encadeamento
    n1->next = n2;
    n2->next = n3;
    n3->next = NULL;

    // Percorrendo a lista
    struct Node* atual = n1;
    while (atual != NULL) {
        printf("%d -> ", atual->valor);
        atual = atual->next;
    }
    printf("NULL\n");

    return 0;
}
```

## Tipos de Linked List

- **Singly Linked List (lista simplesmente encadeada)**  
    Cada nó aponta apenas para o próximo.
    
- **Doubly Linked List (lista duplamente encadeada)**  
    Cada nó possui ponteiro para o próximo **e** para o anterior, permitindo navegação nos dois sentidos.
    
- **Circular Linked List**  
    O último nó aponta para o primeiro, formando um ciclo.