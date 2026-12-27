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


### LSP compliance hinges on three broad categories of rules, each with sub-rules:

### 1. Signature Rules:

Ensure that method overrides preserve the contractual interface of the parent:

- a. Method Argument Rule

    The overridden method in the subclass must accept the same argument types as the parent, or wider (a “broader” type up the inheritance chain).

    Ex: If the parent method takes a String, the child override must also take String (or a supertype, e.g., Object), never an unrelated type like Integer.
    
- b. Return Type Rule

    The subclass’s return type must be the same as the parent’s, or narrower (a subtype)

    Ex: Covariant returns are allowed (e.g., parent returns Animal; child can return Dog), but not contravariant (e.g., child cannot return Object if the parent returns
Animal)

- c. Exception Rule

    The subclass may throw fewer or more specific exceptions than the parent, but never broader exceptions that the client is not expecting.

    Ex: If the parent method declares it throws RuntimeError, the child can throw IndexOutOfBoundsException (a subtype) but not a totally unrelated exception like OutOfMemoryError if it isn’t within that hierarchy.

### 2. Property Rules:

Ensure that the subclass preserves key “properties” of the parent class:

- a. Class Invariant

    Any invariant (a condition that must always hold true) specified on the parent must not be violated by the subclass.

    Ex: A BankAccount class may mandate that balance >= 0. A subclass CheatAccount that allows negative balances breaks this invariant and thus violates LSP.

- b. History Constraint

    The subclass must preserve the “history” or lifecycle behavior of the parent. It cannot remove or disable operations that clients expect to always work.

    Ex:  A FixedDepositAccount (subclass) that throws an exception on every withdrawal violates the parent’s guarantee that withdrawal is always allowed.


### 3. Method Rules

Ensure that method-specific preconditions and postconditions remain consistent:

- a. Precondition (Method Rule – Before Execution)

    Preconditions specify what must be true before a method executes.

    A subclass may weaken (make less strict) the precondition (accept a broader range of inputs), but must not strengthen it (require more than the parent).

    Ex: Parent requires 0 ≤ x ≤ 5; child can accept 0 ≤ x ≤ 10 (weaker), but not 0 ≤ x ≤ 3 (stronger), or clients that supply x = 7 would fail.


- b. Postcondition (Method Rule – After Execution)

    Postconditions specify what must be true after a method completes.

    A subclass may strengthen the postcondition (guarantee more), but must not weaken it (guarantee less).

    Ex: Parent brake() method guarantees “speed decreases”; a subclass HybridCar may also increase battery charge (strengthening), but must never leave speed unchanged or increased (weakening).



## I — Interface Segregation Principle (ISP)

Clients should not be forced to implement methods they do not need.

Instead of creating one large interface containing many unrelated methods, create multiple smaller interfaces with specific responsibilities.

or

Many client specific interface are better than one general purpose interface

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

High-level modules should not depend on low-level modules but rather both should depend on abstractions.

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