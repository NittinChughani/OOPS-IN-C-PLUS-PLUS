# C++ Object-Oriented Programming (OOP) Collection

A comprehensive repository containing C++ source code implementations that demonstrate the core concepts, principles, and pillars of **Object-Oriented Programming (OOP)**.

## 🚀 Core OOP Pillars Covered

This repository includes practical examples of the four fundamental pillars of OOP:

* **Encapsulation:** Binding data and methods together into classes while restricting direct access using access specifiers (`public`, `private`, `protected`).
* **Abstraction:** Hiding complex implementation details and showing only the essential features using abstract classes and pure virtual functions.
* **Inheritance:** Creating new classes (derived) from existing classes (base) to re-use code efficiently (Single, Multiple, Multilevel, and Hierarchical inheritance).
* **Polymorphism:** Allowing objects to take on multiple forms. Covered via **Compile-time** (Function & Operator Overloading) and **Runtime** (Virtual Functions & Overriding) polymorphism.

## 📂 Project Structure

```text
├── Concepts/
│   ├── Encapsulation.cpp
│   ├── Abstraction.cpp
│   ├── Inheritance.cpp
│   └── Polymorphism.cpp
├── Advanced/
│   ├── Constructors_Destructors.cpp
│   ├── Friend_Functions.cpp
│   └── Virtual_Destructors.cpp
└── README.md
```

## 🛠️ How to Use This Code

All code files in this repository are written as **standalone, independent programs**. You do not need to clone the entire project to run them.

1. Browse the folders and open any `.cpp` file you want to test.
2. Click the **Copy** icon in the top-right corner of the code block on GitHub.
3. Paste the code into **any IDE that supports C++** (such as VS Code, CLion, Code::Blocks, Dev-C++, or Xcode).
4. Save the file and hit **Run/Compile**.

### Compile from the terminal

If you have a C++ compiler installed, you can also run an example without an IDE. Open a terminal in the folder containing the chosen file and replace `example.cpp` with its actual filename:

```sh
g++ -std=c++17 -Wall -Wextra "example.cpp" -o example
```

Run `./example` on Linux/macOS or `.\\example.exe` in Windows PowerShell. Compile each standalone example separately, rather than combining files with multiple `main()` functions into one executable.

## 📝 License
This project is open-source and available under the [MIT License](LICENSE).
