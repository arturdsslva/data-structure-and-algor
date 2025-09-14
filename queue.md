Uma **queue** (fila) é uma **estrutura de dados linear** que segue a disciplina de acesso conhecida como **FIFO** (_First In, First Out_), ou seja, o **primeiro elemento inserido é o primeiro a ser removido**.

Você pode imaginar como uma fila em um banco ou supermercado: quem chega primeiro, sai primeiro.

## 1. Características principais

- **Ordem FIFO**: inserções acontecem no final da fila (**enqueue**) e remoções no início (**dequeue**).
    
- **Acesso restrito**: diferente de arrays ou listas, não é possível acessar diretamente um elemento arbitrário no meio; só se interage pela “cabeça” e pela “cauda”.
    
- **Operações típicas**:
    
    - `enqueue(x)` → insere um elemento no final.
        
    - `dequeue()` → remove e retorna o primeiro elemento.
        
    - `peek()` ou `front()` → consulta o primeiro elemento sem removê-lo.
        
    - `isEmpty()` → verifica se a fila está vazia.

## 2. Implementações

### a) Com **arrays** (ou vetores)

Simples de implementar, mas pode exigir realocação ou movimentação de elementos.

### b) Com **listas encadeadas**

Mais eficiente para filas dinâmicas, já que inserções/remoções não precisam deslocar elementos — apenas ajustar ponteiros.

## 3. Variações de Queue

- **Deque (Double-Ended Queue)**: permite inserções e remoções tanto no início quanto no fim.
    
- **Priority Queue**: cada elemento tem uma prioridade, e o próximo a sair é o de maior prioridade, não necessariamente o mais antigo.
    
- **Circular Queue**: quando implementada em array, os índices da frente e traseira “dão a volta” (útil para economizar memória).

Exemplo em C:

```C
#include <stdio.h>
#include <stdlib.h>

// Estrutura de nó
struct Node {
    int valor;
    struct Node* next;
};

// Estrutura da fila
struct Queue {
    struct Node* front; // início
    struct Node* rear;  // fim
};

// Inicializa a fila
void init(struct Queue* q) {
    q->front = q->rear = NULL;
}

// Verifica se está vazia
int isEmpty(struct Queue* q) {
    return q->front == NULL;
}

// Enfileirar (enqueue)
void enqueue(struct Queue* q, int valor) {
    struct Node* novo = malloc(sizeof(struct Node));
    if (!novo) {
        printf("Erro de alocacao!\n");
        return;
    }
    novo->valor = valor;
    novo->next = NULL;

    if (q->rear == NULL) {
        // Fila estava vazia
        q->front = q->rear = novo;
        return;
    }

    q->rear->next = novo;
    q->rear = novo;
}

// Desenfileirar (dequeue)
int dequeue(struct Queue* q) {
    if (isEmpty(q)) {
        printf("Fila vazia!\n");
        return -1;
    }

    struct Node* temp = q->front;
    int valor = temp->valor;

    q->front = q->front->next;

    if (q->front == NULL) {
        q->rear = NULL; // fila ficou vazia
    }

    free(temp);
    return valor;
}

// Olhar o primeiro elemento
int peek(struct Queue* q) {
    if (isEmpty(q)) {
        printf("Fila vazia!\n");
        return -1;
    }
    return q->front->valor;
}

// Exibir fila
void printQueue(struct Queue* q) {
    struct Node* atual = q->front;
    while (atual != NULL) {
        printf("%d -> ", atual->valor);
        atual = atual->next;
    }
    printf("NULL\n");
}

// Exemplo de uso
int main() {
    struct Queue q;
    init(&q);

    enqueue(&q, 10);
    enqueue(&q, 20);
    enqueue(&q, 30);

    printQueue(&q); // 10 -> 20 -> 30 -> NULL

    printf("Saiu: %d\n", dequeue(&q)); // 10
    printf("Saiu: %d\n", dequeue(&q)); // 20

    printQueue(&q); // 30 -> NULL

    printf("Primeiro da fila: %d\n", peek(&q)); // 30

    return 0;
}
```

Saida esperada:

```
10 -> 20 -> 30 -> NULL
Saiu: 10
Saiu: 20
30 -> NULL
Primeiro da fila: 30
```