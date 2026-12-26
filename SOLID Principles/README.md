# SOLID Principles

SOLID is a collection of five important object-oriented design principles that help developers write software that is:
- Maintainable
- Extensible
- Reusable
- Flexible
- Easy to test
- Loosely coupled

These principles are widely used in Low-Level Design (LLD), object-oriented programming, and software development.

SOLID was introduced as a set of principles popularized by Robert C. Martin (Uncle Bob).

### What does SOLID stand for?

- S -> Single Responsibility Principle (SRP)
- O -> Open/Closed Principle (OCP)
- L -> Liskov Substitution Principle (LSP)
- I -> Interface Segregation Principle (ISP)
- D -> Dependency Inversion Principle (DIP)

## S — Single Responsibility Principle (SRP)

A class should have only one reason to change.

This means a class should have one well-defined responsibility.

Ex:

Suppose you are building an employee management application.<br>
You create an Employee class that handles:
1. Employee information
2. Salary calculation
3. Saving employee details to the database
4. Generating employee reports

At first, this might seem convenient because everything related to employees is in one class.

But there is a problem.

Imagine:
- The salary calculation logic changes.
- The database technology changes.
- The report format changes.
You will need to modify the same Employee class for completely different reasons.

This makes the class difficult to maintain and test.

<b>Solution :</b> Separate responsibilities into different classes.

Note : SRP means separating different responsibilities into different classes so that each class has one clear reason to change.

## O — Open/Closed Principle (OCP)

Software entities such as classes, modules, and functions should be Open for extension and Closed for modification.

<b>Open for extension:</b> We should be able to add new functionality.

<b>Closed for modification:</b> We should avoid modifying existing, stable code every time we add a new feature.

Ex:

Suppose you are building a payment application.

Initially, you support two payment methods:
- UPI
- Credit Card
Later, you want to add:
- Net Banking
- Wallet
- PayPal

If your code uses multiple if-else conditions, you need to modify the existing class every time you add a payment method.

This can introduce bugs in existing functionality.

Every time we introduce a new payment method, we need to modify PaymentService.

This makes the class increasingly difficult to maintain.

<b>Solution:</b> Instead of writing all payment logic in one class, we use an interface.

<b>Note:</b> OCP means adding new functionality by extending existing abstractions instead of repeatedly modifying existing classes.

OCP doesn't mean existing code can never be modified. Bug fixes and genuine requirement changes may still require modifications. The goal is to minimize unnecessary changes.

## L — Liskov Substitution Principle (LSP)

Objects of a parent class should be replaceable with objects of its child classes without changing the correctness or expected behavior of the program.

Subtypes must be substitutable for their base types without altering the correctness of the program.

or

subclasses should be substitutable for their base classes

(In simple terms code should not break if client pass chiled class obj insted of parent class obj)

Ex:

Suppose we have a parent class called Bird.

It has a method called fly().

Now we create child classes:
- Sparrow
- Eagle
- Penguin
Sparrow and Eagle can fly, but Penguin cannot fly.

If Penguin inherits from Bird and is forced to implement fly(), we have a design problem.

Instead of putting flying behavior inside the general Bird class, separate it into an interface.

<b>Note:</b> LSP means a child class must be able to replace its parent class without breaking the expected behavior of the application.

![alt text](../diagrams/LSP.png)

## I — Interface Segregation Principle (ISP)

Clients should not be forced to depend on methods they do not use.

Instead of creating one large interface containing many unrelated methods, create multiple smaller interfaces with specific responsibilities.

Ex:

Suppose we are building a machine management application.

We have different machines:
- Basic Printer
- Advanced Printer
- Scanner
- Fax Machine
A Basic Printer can only print.

An Advanced Printer can:
- Print
- Scan
- Fax
Now suppose we create one interface containing all three methods.

The Basic Printer will be forced to implement methods that it doesn't support.

```java
interface Machine {

    void print();

    void scan();

    void fax();
}
```

<b>Solution:</b> Separate the large interface into smaller interfaces.

```java
interface Printer {
    void print();
}
```
```java
interface Scanner {
    void scan();
}
```
```java
interface Fax {
    void fax();
}
```

<b>Note:</b> ISP means creating small, specific interfaces so that implementing classes only implement the functionality they actually need.

## D — Dependency Inversion Principle (DIP)

High-level modules should not depend on low-level modules. Both should depend on abstractions.

Abstractions should not depend on details. Details should depend on abstractions.

This is one of the most important SOLID principles, especially when working with Spring Boot.

Ex:

Suppose we are developing a notification system.

We have:
- NotificationService → Handles notification operations.
- EmailService → Sends emails.
- SMSService → Sends SMS.
Here:

High-level module: NotificationService

It contains the main business logic of sending notifications.

Low-level modules: EmailService and SMSService

They contain the implementation details of sending notifications.

`NotificationService` directly depends on `EmailService`.

Now suppose we want to send `SMS` instead of `email`.

We need to modify `NotificationService`. If we want to support `WhatsApp` notifications, we need to modify it again.

This creates tight coupling.

<b>Solution:</b> Instead of depending on a concrete class, depend on an abstraction (interface).

```java
interface Notification {
    void send();
}
```
```java
class EmailService implements Notification {
    @Override
    public void send() {
        System.out.println("Sending Email");
    }
}
```
```java
class SMSService implements Notification {
    @Override
    public void send() {
        System.out.println("Sending SMS");
    }
}
```
```java
class NotificationService {

    private Notification notification;

    NotificationService(Notification notification) {
        this.notification = notification;
    }

    void sendNotification() {
        notification.send();
    }
}
```