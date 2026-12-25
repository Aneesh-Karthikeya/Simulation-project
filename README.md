# Ticket Reservation Simulation

Seat booking in C, built to practise three data structures.

| Structure | Used for |
|---|---|
| Linked list | The seats |
| Queue | The waiting list, first come first served |
| Stack | Undoing the last cancellation |

When a booked seat is cancelled, it goes straight to the first person on the waiting list. If nobody is waiting, the cancellation can be undone.

## Run it
```bash
gcc ticket_reservation.c -o ticket_reservation
./ticket_reservation
```
