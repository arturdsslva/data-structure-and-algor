Na ciência da computação, **Big O Notation** (ou **Notação Big O**) é uma forma matemática de descrever o **comportamento assintótico** de algoritmos, ou seja, como o tempo de execução (ou uso de memória) de um algoritmo cresce em relação ao tamanho da entrada **n**. 

### Objetivo

- Avaliar a **eficiência** de algoritmos.
    
- Comparar diferentes soluções sem depender de hardware ou implementações específicas.
    
- Enfatizar o que acontece quando **n** se torna muito grande.

### Exemplos Comuns de Complexidades

1. **O(1)O(1)O(1) – Constante**  
    O tempo não depende do tamanho da entrada.  
    Exemplo: acessar um elemento específico de um array.
    
2. **O(log⁡n)O(\log n)O(logn) – Logarítmica**  
    Cresce lentamente, muito eficiente para grandes entradas.  
    Exemplo: busca binária.
    
3. **O(n)O(n)O(n) – Linear**  
    Tempo cresce proporcionalmente ao tamanho da entrada.  
    Exemplo: percorrer todos os elementos de uma lista.
    
4. **O(nlog⁡n)O(n \log n)O(nlogn)**  
    Típica de algoritmos de ordenação eficientes.  
    Exemplo: mergesort, quicksort (médio caso).
    
5. **O(n2)O(n^2)O(n2) – Quadrática**  
    Tempo cresce rapidamente; comum em algoritmos com laços aninhados.  
    Exemplo: bubble sort, seleção.
    
6. **O(2n)O(2^n)O(2n) – Exponencial**  
    Cresce extremamente rápido; inviável para grandes entradas.  
    Exemplo: resolver problemas de força bruta como subset sum.
    
7. **O(n!)O(n!)O(n!) – Fatorial**  
    Crescimento explosivo.  
    Exemplo: gerar todas as permutações de um conjunto.