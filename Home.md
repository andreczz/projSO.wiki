# Integrantes

André Araujo Cizotti || RA: 10409439

Samuel Lopes Pereira || RA:10403767

Giovanni Alves Lavia || RA: 10409448

<hr>

# Código Fonte:
<hr>

    #define _GNU_SOURCE

    #include <stdlib.h>

    #include <malloc.h>

    #include <sys/types.h>

    #include <sys/wait.h>

    #include <signal.h>

    #include <sched.h>

    #include <stdio.h>

    #include <semaphore.h>

     // 64kB stack

    #define FIBER_STACK (1024*64)

     struct c {

     int saldo; };

     typedef struct c conta;
     conta from, to;

     int valor;

     sem_t mutex;

    // The child thread will execute this function

    int transferencia(void *arg) {

     sem_wait(&mutex); // Entrando na região crítica


    if (from.saldo >= valor) {

    from.saldo -= valor;

    to.saldo += valor;

    }

    printf("Transferência concluída com sucesso! \n");

    printf("Saldo de c1: %d\n", from.saldo);
  
    printf("Saldo de c2: %d\n", to.saldo);

    sem_post(&mutex); // Saindo da região crítica

    return 0; 

    }

    int main() {

    void *stack;
 
    pid_t pid;

    int i;

    // Inicializando o semáforo

    sem_init(&mutex, 0, 1);

    // Allocate the stack

    stack = malloc(FIBER_STACK);

    if (stack == 0) {

    perror("malloc: could not allocate stack");

    exit(1);
    }

    // Todas as contas começam com saldo 100

    from.saldo = 100;

    to.saldo = 100;

    printf("Transferindo 10 para a conta c2\n");

    valor = 10;

    for (i = 0; i < 100; i++) { // Ajuste para permitir até 100 transações simultâneas

    // Call the clone system call to create the child thread

    pid = clone(&transferencia, (char *)stack + FIBER_STACK,

                SIGCHLD | CLONE_FS | CLONE_FILES | CLONE_SIGHAND | CLONE_VM, 0);

     if (pid == -1) {

        perror("clone");

        exit(2);
    }

    }
  
    // Aguardando todas as transações serem concluídas

    for (i = 0; i < 100; i++) {

    wait(NULL);

    }

    // Liberando o semáforo

    sem_destroy(&mutex);

    // Free the stack

    free(stack);

    printf("Transferências concluídas e memória liberada. \n");

    return 0;

    }

<hr>

## Contribuições Individuais:

Durante o projeto, decidimos dividir as contribuições de cada um dos integrantes da seguinte maneira:

André ficou encarregado da Parte 1, que consiste na inicialização das contas e alocação de memória para as threads. Essa parte é crucial para garantir que as contas estejam configuradas corretamente antes do início das transferências e que haja memória disponível para as threads.
Especificamente, André foi responsável por configurar as contas iniciais com um saldo de 100 unidades cada, garantindo um estado inicial consistente para as transações. Além disso, ele foi encarregado de alocar memória suficiente para a pilha das threads, utilizando o tamanho especificado de 64kB para cada uma delas.

Samuel assumiu a Parte 2, que consiste na implementação da lógica de transferência de fundos dentro da função transferencia, incluindo a proteção da região crítica com semáforo/mutex.
Essa parte do código é crítica para garantir a integridade dos dados durante as transferências de fundos entre as contas "from" e "to". Samuel foi responsável por implementar a lógica dentro da função transferência para verificar se o saldo da conta "from" é suficiente para a transferência, e se for, realizar a transferência atualizando os saldos das contas "from" e "to" de forma segura.

Giovanni foi responsável pela Parte 3, que incluiu a inicialização do semáforo/mutex, definição do valor de saldo para transferência, execução das threads e aguardo da conclusão das transações.
Nessa parte crucial do código, Giovanni inicializou o semáforo ou mutex, garantindo que a região crítica do código fosse protegida contra condições de corrida durante as transferências de fundos. Isso envolveu a chamada da função sem_init para inicializar o semáforo/mutex com os valores adequados para controle de acesso concorrente.
