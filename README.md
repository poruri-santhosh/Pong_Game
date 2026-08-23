# 🏓 Classic Python Pong Game

A clean, object-oriented implementation of two-player Pong built using Python's standard `turtle` graphics engine.

---

## 🛠️ Concepts Used

* **Object-Oriented Programming (OOP):** Custom `Paddle` and `Ball` classes inheriting from `turtle.Turtle`.
* **Collision Logic:** Dynamic coordinate calculations for paddle hits and boundary rebounds.
* **Event Handling:** Asynchronous keyboard event binding for fluid dual-player inputs.
* **Game Loop:** Real-time state updates using standard frame updates.

---

## 🎮 How to Play

* Deflect the ball using your paddle to prevent it from reaching your boundary.
* Each successful pass beyond your opponent's paddle grants 1 point.

### Controls

| Player | Move Up | Move Down |
| :--- | :--- | :--- |
| **Player A** (Left) | `W` | `S` |
| **Player B** (Right) | `Up Arrow` | `Down Arrow` |

---

## 🚀 Execution

Run directly using Python 3 without external libraries:

```bash
python pong.py
