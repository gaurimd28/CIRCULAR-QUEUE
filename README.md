# 🔁 Circular Queue Implementation in C++

This project implements a **Circular Queue** using **Object-Oriented Programming (OOP)** concepts in **C++**.  
It provides a **menu-driven interface** for performing queue operations like **enqueue, dequeue, display, and count**, while maintaining queue size efficiently using a **fixed-size circular array**.

This project is ideal for students learning **data structures** and understanding how **queues** work internally with **front**, **rear**, and **modulus-based circular indexing**.

---

## 🧠 Project Overview

A **Circular Queue** is a linear data structure that follows the **FIFO (First In First Out)** principle.  
Unlike a normal queue, when the queue reaches its end, it **wraps around** to utilize the empty spaces at the beginning of the array — making it more efficient in memory usage.

This C++ implementation demonstrates:
- The working of **Circular Queue** logic using array indexing and modular arithmetic
- Use of **classes and encapsulation** in OOP
- Real-time **menu-driven interaction** for testing all queue operations

---

## ⚙️ Features

✅ Dynamic user interaction via menu-driven system  
✅ Enqueue (Insert) and Dequeue (Remove) operations  
✅ Check whether the queue is **Empty** or **Full**  
✅ Display all elements currently in the queue  
✅ Count the total number of items present in the queue  
✅ Uses **modular arithmetic (`%`)** for circular index management  
✅ Demonstrates **encapsulation** and **data abstraction** via private and public class members  

---

## 🧩 Class Structure

```cpp
class CircularQueue {
  private:
    int front;
    int rear;
    int arr[5];
    int itemCount;

  public:
    CircularQueue();
    bool isEmpty();
    bool isFull();
    void enqueue(int val);
    int dequeue();
    int count();
    void display();
};
