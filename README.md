# BST Car Booking System

A console-based car booking system written in Java that uses **Binary Search Trees (BST)** to manage customer and car records. The project implements two different versions of the BST — one using arrays and one using linked nodes — so the two approaches can be compared directly.

## Features

- Add, search, and manage **car** records using a BST
- Add, search, and manage **customer** records using a BST
- Two interchangeable BST implementations for each entity:
  - **Array-based BST** (`ArrayCarBST`, `ArrayCustomerBST`)
  - **Linked-node BST** (`LinkedCarBST`, `LinkedCustomerBST`)
- `TreeSelector` lets the user choose which implementation (array-based or linked) to use at runtime, then routes operations to the corresponding class
- Core booking logic handled in `BookingSystem`

## Tech Stack

- **Java** (uses Java Modules — see `module-info.java`)
- No external libraries — built using core Java + custom data structures

## Project Structure

```
src/
├── module-info.java
└── semesterfinalproj/
    ├── Main.java                # Entry point
    ├── BookingSystem.java       # Core booking logic
    ├── TreeSelector.java        # Lets user pick array-based vs linked BST
    ├── CarNode.java             # Node structure for car BST
    ├── CustomerNode.java        # Node structure for customer BST
    ├── ArrayCarBST.java         # Array-based BST for cars
    ├── LinkedCarBST.java        # Linked-node BST for cars
    ├── ArrayCustomerBST.java    # Array-based BST for customers
    └── LinkedCustomerBST.java   # Linked-node BST for customers
```

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/abdullahbinkamran/bst-car-booking-system.git
   ```
2. Open the project in Eclipse (or any Java IDE) as an existing project, or compile manually:
   ```bash
   cd bst-car-booking-system/src
   javac semesterfinalproj/*.java module-info.java
   java semesterfinalproj.Main
   ```
3. Follow the console prompts to choose a BST implementation and manage car/customer bookings.

## What This Project Demonstrates

- Implementing core data structures (Binary Search Trees) from scratch in two different ways
- Comparing array-based vs. linked-node tree implementations
- Applying BSTs to a real-world style problem (booking/record management)
- Object-oriented design in Java (separate node, tree, and system logic classes)

## Author

**Abdullah Bin Kamran**
[GitHub](https://github.com/abdullahbinkamran)


## Authors

Built by [Abdullah Bin Kamran](https://github.com/abdullahbinkamran) and [Ahmad Mustafa Kiani](https://www.linkedin.com/in/ahmad-mustafa-kiani-8428bb38a/).
