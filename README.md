# The Dining Philosophers Problem in Go

This repository contains a Go implementation of the **Dining Philosophers problem**, a classic synchronization puzzle originally formulated by **Edsger Dijkstra**. It demonstrates the challenges of resource allocation and deadlock prevention in concurrent systems.



## 🍝 The Problem Overview

Five philosophers sit around a circular table. Between each pair of philosophers is a single fork. To eat, a philosopher must have **two forks** (one in each hand). 

The dilemma arises because:
1.  Philosophers spend their time either **thinking** or **eating**.
2.  They can only eat if they can acquire both the fork to their left and the fork to their right.
3.  If every philosopher picks up their left fork simultaneously, they will all wait forever for a right fork that will never be available—this is a **deadlock**.

## 🛠 The Solution: Hierarchy of Resources

This implementation solves the deadlock by enforcing a **resource hierarchy**. 
* Philosophers always attempt to pick up the **lower-numbered fork first**.
* By breaking the circular wait (symmetry), we ensure that at least one philosopher can always pick up two forks and finish their meal.

---

## ⚙️ Logic & Implementation

### Core Components
* **Goroutines:** Each philosopher runs in their own concurrent thread.
* **Mutexes (`sync.Mutex`):** Each fork is represented by a mutex to ensure it can only be held by one philosopher at a time.
* **WaitGroups (`sync.Waitgroup`):** * `seated`: Ensures all philosophers are at the table before anyone starts reaching for forks.
    * `wg`: Ensures the main program doesn't exit until every philosopher has finished eating and left the table.

### Configuration Variables
| Variable | Description |
| :--- | :--- |
| `hunger` | How many times each philosopher must eat (default: 3). |
| `eatTime` | Duration of the eating process. |
| `thinkTime` | Duration of the thinking process. |

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/alexanderthegreat96/dining-philosophers-go.git
   ```
2. **Tidy**
   ```bash
   go mod tidy
   ```
3. **Run**
   ```bash
   go run . 
   ```
