# Student Subscription & Payment Management System

## Overview

This project is a simple Java application that manages student subscriptions and payment records. It was originally developed as an **Introduction to Programming project** and demonstrates fundamental concepts of object oriented programming and file handling in Java.

The system allows a student to have a subscription type with a defined duration and multiple associated payment records. The application also demonstrates how program data can be backed up to a file.

This repository is part of my learning journey in software engineering, and future versions will gradually improve the architecture and functionality of the project.

---

## Features

* Store and manage student information
* Assign a subscription type with start and end dates
* Record multiple payment transactions for a student
* Save student and payment data to a text file for backup
* Demonstrate basic object oriented design in Java

---

## Technologies Used

* **Java (JDK 8 or higher)**
* Java Collections (`ArrayList`)
* File I/O (`FileWriter`, `PrintWriter`)
* Date handling (`Date`, `Calendar`)
* Object-Oriented Programming principles

---

## Project Structure

**Student**
Stores student information such as name, university ID, program, subscription type, and payment records.

**SubscriptionType**
Represents the subscription plan and stores its start and end dates.

**PaymentRecord**
Represents an individual payment with its date and amount.

**DateUtils**
Utility class used for parsing date strings in `yyyy-MM-dd` format.

**Main**
Contains the program entry point, sample data creation, and file backup functionality.

---

## How to Run

1. Clone the repository

```
git clone https://github.com/yourusername/student-subscription-system.git
```

2. Navigate to the project directory

```
cd student-subscription-system
```

3. Compile the program

```
javac Main.java
```

4. Run the application

```
java Main
```

The program will create a sample student, assign a subscription, add payment records, and generate a file called:

```
student_details.txt
```

---

## Example Output

Example content of `student_details.txt`:

```
Name: John Doe
University ID: 123456
Program: Computer Science
Subscription Type: Monthly

Payment Records:
Payment Date: Mon May 27 15:45:32 UTC 2025, Amount: 10.0
Payment Date: Mon May 27 15:45:32 UTC 2025, Amount: 20.0
```

---

## Future Improvements

Planned improvements for future versions of the project include:

* Adding a command line interface for user interaction
* Allowing dynamic input instead of hard coded sample data
* Supporting multiple students in the system
* Implementing file loading in addition to file saving
* Migrating date handling to the modern Java Time API
* Adding a graphical user interface using JavaFX
* Integrating a database such as SQLite for persistent storage

---

## Learning Goals

This project demonstrates foundational programming concepts including:

* Class design and encapsulation
* Object relationships
* Lists and collections
* File handling in Java
* Basic system design

---

## License

This project is released under the **MIT License** and is free to use, modify, and distribute.
