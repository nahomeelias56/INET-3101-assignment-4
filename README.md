# Updated Colossus Airlines Reservation System

## Problem Statement

Colossus Airlines operates a single plane with a seating capacity of 48 seats and runs two flights daily — an outbound and an inbound trip. The goal of this program is to provide a seat reservation system that manages passenger assignments for both flights. The system must support viewing empty seats, listing passengers alphabetically, assigning passengers to seats, and deleting seat assignments. All reservation data must persist between program runs by being stored in and loaded from files, so that no data is lost when the program terminates.

---

## Describe the Solution

The solution is implemented in a single C file (`solution.c`) using an array of structs to represent the 48 seats on each flight. Each `Seat` struct stores a seat ID, an assignment flag (0 for empty, 1 for assigned), and the passenger's first and last name.

The program uses a two-level menu system. The first-level menu lets the user select the outbound flight, the inbound flight, or quit. The second-level menu provides flight-specific operations: showing the number of empty seats, listing empty seats, displaying an alphabetical passenger list, assigning a seat, and deleting an assignment.

Data persistence is handled with two binary files — `outbound.dat` and `inbound.dat` — one for each flight. On startup, `load_seats()` reads each file using `fread()`. If a file does not exist (first run), the seats are initialized as empty. After every assignment or deletion, `save_seats()` immediately writes the full seat array to the appropriate file using `fwrite()`, ensuring no changes are lost even if the program exits unexpectedly.

Alphabetical sorting is handled by copying only assigned seats into a temporary array and sorting it with `qsort()` using a custom comparator that sorts by last name first, then first name. Both the assign and delete operations allow the user to abort at any input step by entering `0` or typing `abort`.

---

## Pros and Cons

### Pros

- **Simple and readable design** — The struct-based approach maps naturally to the problem, making the code easy to follow and maintain
- **Immediate persistence** — Data is saved after every single change, so no reservation is ever lost due to an unexpected exit
- **Independent flight management** — Each flight has its own seat array and data file, keeping the two completely separate
- **Graceful first-run handling** — If no data file exists, the program initializes empty seats automatically without crashing
- **Abort support** — Users can cancel both assignment and deletion at any input prompt, preventing accidental changes
- **Alphabetical sorting** — `qsort` with a custom comparator efficiently handles passenger listing without modifying the original array

### Cons

- **No input sanitization** — Long names could overflow the 50-character buffers; using `fgets` with size limits would be safer
- **Binary file format** — The `.dat` files are not human-readable, making it difficult to inspect or manually edit reservation data outside the program
- **Full array rewrite on every save** — The entire 48-seat array is written to disk after each change, even if only one seat changed; this is fine at this scale but would be inefficient for larger datasets
- **No concurrent access protection** — If two instances of the program ran simultaneously, they could overwrite each other's data files
- **Data tied to struct layout** — If the `Seat` struct is ever changed (e.g., longer name fields), old `.dat` files become unreadable and incompatible

<img width="909" height="771" alt="Screenshot 2026-04-12 at 9 46 54 PM" src="https://github.com/user-attachments/assets/b4440fb5-4c20-4ba5-be90-55de71b55b95" />
