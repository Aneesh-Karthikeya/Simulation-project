#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct SeatNode {
    int seatNo;
    int booked;
    char name[50];
    struct SeatNode *next;
} SeatNode;

typedef struct QNode {
    char name[50];
    struct QNode *next;
} QNode;

typedef struct Queue {
    QNode *front;
    QNode *rear;
} Queue;

typedef struct StackNode {
    int seatNo;
    char name[50];
    struct StackNode *next;
} StackNode;

typedef struct Stack {
    StackNode *top;
} Stack;

SeatNode* createSeats(int n) {
    SeatNode *head = NULL, *tail = NULL;
    for (int i = 1; i <= n; i++) {
        SeatNode *node = malloc(sizeof(SeatNode));
        node->seatNo = i;
        node->booked = 0;
        node->name[0] = '\0';
        node->next = NULL;
        if (!head) head = tail = node;
        else {
            tail->next = node;
            tail = node;
        }
    }
    return head;
}

SeatNode* findSeat(SeatNode *head, int seatNo) {
    while (head) {
        if (head->seatNo == seatNo) return head;
        head = head->next;
    }
    return NULL;
}

SeatNode* findFreeSeat(SeatNode *head) {
    while (head) {
        if (!head->booked) return head;
        head = head->next;
    }
    return NULL;
}

void initQueue(Queue *q) {
    q->front = q->rear = NULL;
}

int isQueueEmpty(Queue *q) {
    return q->front == NULL;
}

void enqueue(Queue *q, const char *name) {
    QNode *node = malloc(sizeof(QNode));
    strcpy(node->name, name);
    node->next = NULL;
    if (q->rear == NULL) q->front = q->rear = node;
    else {
        q->rear->next = node;
        q->rear = node;
    }
}

int dequeue(Queue *q, char *outName) {
    if (isQueueEmpty(q)) return 0;
    QNode *temp = q->front;
    strcpy(outName, temp->name);
    q->front = temp->next;
    if (q->front == NULL) q->rear = NULL;
    free(temp);
    return 1;
}

void initStack(Stack *s) {
    s->top = NULL;
}

int isStackEmpty(Stack *s) {
    return s->top == NULL;
}

void push(Stack *s, int seatNo, const char *name) {
    StackNode *node = malloc(sizeof(StackNode));
    node->seatNo = seatNo;
    strcpy(node->name, name);
    node->next = s->top;
    s->top = node;
}

int pop(Stack *s, int *seatNo, char *name) {
    if (isStackEmpty(s)) return 0;
    StackNode *temp = s->top;
    *seatNo = temp->seatNo;
    strcpy(name, temp->name);
    s->top = temp->next;
    free(temp);
    return 1;
}

void displaySeats(SeatNode *head) {
    printf("\nCurrent Seat Status:\n");
    printf("Seat\tStatus\tPassenger\n");
    while (head) {
        printf("%d\t%s\t%s\n", head->seatNo,
               head->booked ? "Booked" : "Free",
               head->booked ? head->name : "-");
        head = head->next;
    }
}

void displayWaitingList(Queue *q) {
    printf("\nWaiting List:\n");
    if (isQueueEmpty(q)) {
        printf("(empty)\n");
        return;
    }
    QNode *curr = q->front;
    int pos = 1;
    while (curr) {
        printf("%d. %s\n", pos++, curr->name);
        curr = curr->next;
    }
}

void bookTicket(SeatNode *seats, Queue *waiting) {
    char name[50];
    printf("Enter passenger name (no spaces): ");
    scanf("%49s", name);
    SeatNode *freeSeat = findFreeSeat(seats);
    if (freeSeat) {
        freeSeat->booked = 1;
        strcpy(freeSeat->name, name);
        printf("Ticket booked! Seat number: %d\n", freeSeat->seatNo);
    } else {
        enqueue(waiting, name);
        printf("All seats full. %s added to waiting list.\n", name);
    }
}

void cancelTicket(SeatNode *seats, Queue *waiting, Stack *undoStack) {
    int seatNo;
    printf("Enter seat number to cancel: ");
    scanf("%d", &seatNo);
    SeatNode *seat = findSeat(seats, seatNo);
    if (!seat) {
        printf("Invalid seat number.\n");
        return;
    }
    if (!seat->booked) {
        printf("Seat is already free.\n");
        return;
    }
    char oldName[50];
    strcpy(oldName, seat->name);
    if (!isQueueEmpty(waiting)) {
        char nextName[50];
        dequeue(waiting, nextName);
        strcpy(seat->name, nextName);
        printf("Seat %d reassigned from %s to waiting passenger %s.\n",
               seatNo, oldName, nextName);
    } else {
        push(undoStack, seatNo, oldName);
        seat->booked = 0;
        seat->name[0] = '\0';
        printf("Seat %d cancelled for %s. You can undo this.\n",
               seatNo, oldName);
    }
}

void undoLastCancellation(SeatNode *seats, Stack *undoStack) {
    int seatNo;
    char name[50];
    if (!pop(undoStack, &seatNo, name)) {
        printf("No cancellation to undo.\n");
        return;
    }
    SeatNode *seat = findSeat(seats, seatNo);
    if (!seat) {
        printf("Seat not found. Cannot undo.\n");
        return;
    }
    if (seat->booked) {
        printf("Seat %d is already booked by someone else. Cannot undo.\n",
               seatNo);
        return;
    }
    seat->booked = 1;
    strcpy(seat->name, name);
    printf("Undo successful! Seat %d restored to %s.\n", seatNo, name);
}

int main() {
    int n;
    printf("Enter number of seats: ");
    if (scanf("%d", &n) != 1 || n <= 0) return 1;
    SeatNode *seats = createSeats(n);
    Queue waiting;
    Stack undoStack;
    initQueue(&waiting);
    initStack(&undoStack);
    int choice;
    do {
        printf("\n--- Ticket Reservation Simulation ---\n");
        printf("1. Book ticket\n");
        printf("2. Cancel ticket\n");
        printf("3. Undo last cancellation\n");
        printf("4. View seats\n");
        printf("5. View waiting list\n");
        printf("0. Exit\n");
        printf("Enter choice: ");
        if (scanf("%d", &choice) != 1) break;
        switch (choice) {
            case 1: bookTicket(seats, &waiting); break;
            case 2: cancelTicket(seats, &waiting, &undoStack); break;
            case 3: undoLastCancellation(seats, &undoStack); break;
            case 4: displaySeats(seats); break;
            case 5: displayWaitingList(&waiting); break;
            case 0: printf("Exiting...\n"); break;
            default: printf("Invalid choice.\n");
        }
    } while (choice != 0);

    SeatNode *s = seats;
    while (s) {
        SeatNode *tmp = s;
        s = s->next;
        free(tmp);
    }

    char tmpName[50];
    while (!isQueueEmpty(&waiting)) dequeue(&waiting, tmpName);

    int tmpSeat;
    while (!isStackEmpty(&undoStack)) pop(&undoStack, &tmpSeat, tmpName);

    return 0;
}
