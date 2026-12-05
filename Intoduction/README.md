# Syetem Design

System Design is the process of planning how different components of a software system will work together to build a complete, reliable, scalable, and efficient application.

Before writing code, we decide:
- What components are required?
- How will the components communicate?
- Where will data be stored?
- How will the system handle many users?
- How will we handle failures?
- How will the application remain fast and secure?

### System Design is generally divided into two parts:

- HLD — High-Level Design

    Focuses on the overall architecture of the system.

- LLD — Low-Level Design

    Focuses on the internal implementation of components.

## What id LLD?

Designing the internal structure ("skeleton") of an application by identifying classes/objects, their relationships, data flows, and how DSA solutions plug into this structure.

Core LLD Principles & Focus Areas
1. <b>Scalability:</b>
Handle large user volumes easily.
Code structure should allow rapid, low-effort expansion (adding servers, features).
2. <b>Maintainability:</b>
New features shouldn't break existing ones.
Code should be easy to debug and locate bugs.
3. <b>Reusability:</b>
Write loosely coupled, "plug-and-play" modules (e.g. generic notification or matching algorithms usable across apps like Zomato, Swiggy, Amazon delivery).


### Note : 
<b>DSA:</b> Solves isolated problems (e.g. "find shortest path in an array/graph") using algorithms like binary search, quicksort, Dijkstra's, heaps, etc.

<b>LLD: </b> Determines which objects exist in the system and how they interact, then applies DSA inside that structure.


"If DSA is the brain, LLD is the skeleton of your application."

## What is HLD

High-Level Design (HLD) is the process of designing the overall architecture of a software system by identifying its major components, services, databases, and how they communicate with each other.

It focuses on the big picture of the system, rather than the implementation details of individual classes or methods.

HLD typically involves designing:
- System architecture
- Components and services
- Database selection
- API communication
- Data flow
- Scalability
- Load balancing
- Caching
- Message queues
- Security
- Fault tolerance