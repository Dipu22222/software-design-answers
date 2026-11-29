<div align="center">

# Software Design: Developing Questions

### Model Answers for an Outcome-Based Education (OBE) Question Set

![Course](https://img.shields.io/badge/Course-Software%20Engineering-1f6feb?style=for-the-badge)
![Questions](https://img.shields.io/badge/Questions-6-2da44e?style=for-the-badge)
![Marks](https://img.shields.io/badge/Total%20Marks-40-d29922?style=for-the-badge)
![Duration](https://img.shields.io/badge/Duration-1%20Hour-8250df?style=for-the-badge)
![Bloom's](https://img.shields.io/badge/Bloom's-C1%20%26%20C2-cf222e?style=for-the-badge)

**Also available as a PDF:** [Software_Design_Answers.pdf](Software_Design_Answers.pdf)

</div>

---

| | |
|---|---|
| **Name** | `[Your Name]` |
| **Student ID** | `[Your ID]` |
| **Section / Batch** | `[Your Section / Batch]` |
| **Submitted to** | `[Teacher's Name]` |

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Assessment Overview](#2-assessment-overview)
- [3. Question to CO Mapping](#3-question-to-co-mapping)
- [4. Questions and Answers](#4-questions-and-answers)
  - [Q1. Software Design and Its Process](#q1-software-design-and-its-process)
  - [Q2. Coupling and Cohesion](#q2-coupling-and-cohesion)
  - [Q3. Software Architecture and Architectural Styles](#q3-software-architecture-and-architectural-styles)
  - [Q4. Model-View-Controller (MVC)](#q4-model-view-controller-mvc)
  - [Q5. Gang of Four (GoF) Design Patterns](#q5-gang-of-four-gof-design-patterns)
  - [Q6. User-Interface (UI) Design Principles](#q6-user-interface-ui-design-principles)
- [5. Marks Verification](#5-marks-verification)
- [6. References](#6-references)

---

## 1. Introduction

This repository contains the answers to a six-question **Software Design** assessment. The questions cover the software design process, coupling and cohesion, software architecture, the Model-View-Controller (MVC) style, the Gang of Four (GoF) design patterns, and user-interface design principles.

Each question is mapped to a **Course Outcome (CO)** and a level of **Bloom's Taxonomy** (C1 Remember or C2 Understand). Each answer is followed by its **suggested marking scheme**, and diagrams are added to make the ideas easier to understand.

> [!NOTE]
> The diagrams are written in [Mermaid](https://mermaid.js.org/), which GitHub renders automatically. The tables titled "general descriptions" (in Q3 and Q5) add a short explanation of some terms. They go slightly beyond the one-line definitions in the lecture material.

---

## 2. Assessment Overview

| Item | Details |
|---|---|
| **Total marks** | 40 |
| **Duration** | 1 hour |
| **Number of questions** | 6 |
| **Cognitive levels** | C1 (Remember / Knowledge) and C2 (Understand / Understanding) only |

```mermaid
pie showData
    title Marks by Bloom's level (total 40)
    "C1 Remember (Q1, Q3, Q5)" : 20
    "C2 Understand (Q2, Q4, Q6)" : 20
```

---

## 3. Question to CO Mapping

| Q | Topic | Bloom's Level | CO | Marks |
|---|---|---|---|---|
| Q1 | Software design and its two major steps | C1 Remember (Knowledge) | CO1 | 5 |
| Q2 | Coupling and cohesion | C2 Understand (Understanding) | CO2 | 5 |
| Q3 | Software architecture and styles | C1 Remember (Knowledge) | CO3 | 5 |
| Q4 | Model-View-Controller (MVC) | C2 Understand (Understanding) | CO3, CO4 | 5 |
| Q5 | Gang of Four (GoF) design patterns | C1 Remember (Knowledge) | CO4 | 10 |
| Q6 | User-interface (UI) design principles | C2 Understand (Understanding) | CO2, CO5 | 10 |
| | | | **Total** | **40** |

---

## 4. Questions and Answers

---

## Q1. Software Design and Its Process

| Marks | Bloom's Level | CO Mapping |
|---|---|---|
| 5 | C1 Remember (Knowledge) | CO1 |

### Question

Define software design. Name the two major steps of the software design process.

### Answer

**Definition.** Software design is a problem-solving process in which software requirements are transformed into a design solution. The requirements are the input to the design process, and the design solution is what the programmers later build.

**The two major steps** of the software design process are:

1. **Architectural design (high-level design):** describes how the software system is organized into components and how the major parts are structured.
2. **Detailed design:** describes the desired behavior and the internal details of those components.

```mermaid
flowchart LR
    R["Software<br/>requirements<br/>(input)"] --> A["Step 1<br/>Architectural<br/>design"]
    A --> D["Step 2<br/>Detailed<br/>design"]
    D --> O["Design models,<br/>artifacts and<br/>rationale (output)"]
```

*Figure 1: The software design process, from requirements to design models.*

**Output of the design process.** The result is a set of models and artifacts that record the important design decisions and the reasons (rationale) behind them. Recording the rationale supports the long-term maintainability of the software, because people who change the system later can see why it was designed the way it was.

### Suggested marking scheme

| Item | Marks |
|---|---|
| Definition of software design | 2 |
| Architectural design | 1.5 |
| Detailed design | 1.5 |
| **Total** | **5** |

[Back to top](#table-of-contents)

---

## Q2. Coupling and Cohesion

| Marks | Bloom's Level | CO Mapping |
|---|---|---|
| 5 | C2 Understand (Understanding) | CO2 |

### Question

Explain the difference between coupling and cohesion. Why is low coupling and high cohesion preferred in software design?

### Answer

**Coupling** measures the degree of interdependence among different components of a software system. **Cohesion** measures the strength of association among the elements within a single component.

| | Coupling | Cohesion |
|---|---|---|
| **What it measures** | Dependencies between components | Relationships among elements within a component |
| **Desirable level** | Low coupling is desirable | High cohesion is desirable |
| **Main benefit** | Reduces the impact of changes in one component on others | Keeps a component focused on a well-defined responsibility |

```mermaid
flowchart TB
    subgraph COUP["Coupling: between components (aim for LOW)"]
        direction LR
        C1["Component A"] -- "depends on" --> C2["Component B"]
        C2 -- "depends on" --> C3["Component C"]
    end
    subgraph COH["Cohesion: within one component (aim for HIGH)"]
        direction TB
        subgraph K["One component"]
            E1["Related<br/>element 1"] --- E2["Related<br/>element 2"]
            E2 --- E3["Related<br/>element 3"]
        end
    end
    COUP ~~~ COH
```

*Figure 2: Coupling is measured between components. Cohesion is measured inside a component.*

**Why low coupling and high cohesion are preferred**

- **Low coupling** is preferred because components become more independent. They are easier to modify, test and maintain, since a change in one component has little effect on the others.
- **High cohesion** is preferred because the responsibilities of a component are closely related and clearly focused, so the component is easier to understand.

**Conclusion:** a good software design generally aims for **low coupling** and **high cohesion**.

### Suggested marking scheme

| Item | Marks |
|---|---|
| Definition of coupling | 1 |
| Definition of cohesion | 1 |
| Differences | 1 |
| Explanation of low coupling and high cohesion | 2 |
| **Total** | **5** |

[Back to top](#table-of-contents)

---

## Q3. Software Architecture and Architectural Styles

| Marks | Bloom's Level | CO Mapping |
|---|---|---|
| 5 | C1 Remember (Knowledge) | CO3 |

### Question

What is software architecture? Name any four architectural styles discussed in the lecture material.

### Answer

**Definition.** Software architecture is the set of structures needed to reason about a software system. These structures comprise **software elements**, the **relationships** among them, and the **properties** of both.

**Four architectural styles:**

1. **Layered architecture**
2. **Event-based architecture**
3. **Model-View-Controller (MVC)**
4. **Pipes-and-Filters architecture**

Another style in the lecture material is the **Blackboard / Repository** architecture.

```mermaid
flowchart TB
    SA["<b>Software architecture</b>"] --> ST["<b>Structures needed to reason<br/>about a software system</b><br/>Software elements<br/>Relationships among them<br/>Properties of both"]
    SA --> STY["<b>Architectural styles</b><br/>Layered<br/>Event-based<br/>Model-View-Controller<br/>Pipes-and-Filters<br/>Blackboard / Repository"]
```

*Figure 3: Software architecture and the architectural styles in the lecture material.*

**The styles in brief (general descriptions)**

| Style | Short description |
|---|---|
| Layered | The system is organized into layers, each built on the one below it. |
| Event-based | Components communicate by announcing and reacting to events. |
| MVC | The application is split into Model, View and Controller (see Q4). |
| Pipes-and-Filters | Data flows through a chain of processing steps (filters) connected by pipes. |
| Blackboard / Repository | Components work on a shared central data store. |

### Suggested marking scheme

| Item | Marks |
|---|---|
| Definition | 2 |
| Any four correct architectural styles (0.75 each) | 3 |
| **Total** | **5** |

[Back to top](#table-of-contents)

---

## Q4. Model-View-Controller (MVC)

| Marks | Bloom's Level | CO Mapping |
|---|---|---|
| 5 | C2 Understand (Understanding) | CO3, CO4 |

### Question

Explain the three components of the Model-View-Controller (MVC) architectural style.

### Answer

The MVC architecture separates an application into three main components:

1. **Model:** represents information and data about the application domain. It manages the application's data and related state.
2. **View:** represents the display of the model in the user interface (UI). It presents information to the user.
3. **Controller:** takes user input, manipulates the model, and causes the view to update appropriately.

```mermaid
flowchart LR
    U(["User"]) -- "input" --> C["Controller"]
    C -- "manipulates" --> M[("Model")]
    C -- "causes update" --> V["View"]
    M -. "data" .-> V
    V -- "display" --> U
```

*Figure 4: How the Model, View and Controller work together.*

**Relationship to the user interface.** In MVC, the user interface is a combination of the **View** and the **Controller**. This separation helps organize the application, because data-related responsibilities (Model) are kept apart from presentation (View) and input handling (Controller).

### Suggested marking scheme

| Item | Marks |
|---|---|
| Model explanation | 1.5 |
| View explanation | 1.5 |
| Controller explanation | 1.5 |
| Relationship / UI statement | 0.5 |
| **Total** | **5** |

[Back to top](#table-of-contents)

---

## Q5. Gang of Four (GoF) Design Patterns

| Marks | Bloom's Level | CO Mapping |
|---|---|---|
| 10 | C1 Remember (Knowledge) | CO4 |

### Question

Classify the Gang of Four (GoF) design patterns into their three categories. Give two examples for each category.

### Answer

The Gang of Four (GoF) design patterns describe communicating objects and classes that are customized to solve a general design problem in a particular context. They are classified into three categories:

| Category | Purpose | Examples |
|---|---|---|
| **Creational** | Deal with object creation mechanisms. | Factory Method, Singleton |
| **Structural** | Deal with the composition of classes and objects. | Adapter, Facade |
| **Behavioral** | Deal with communication and responsibility among objects. | Observer, Strategy |

```mermaid
flowchart TB
    G["<b>Gang of Four (GoF)<br/>design patterns</b>"] --> CR["<b>Creational</b><br/>object creation<br/><br/>Factory Method<br/>Singleton<br/>Abstract Factory<br/>Builder<br/>Prototype"]
    G --> ST["<b>Structural</b><br/>composition of classes<br/>and objects<br/><br/>Adapter<br/>Facade<br/>Bridge<br/>Composite<br/>Decorator<br/>Flyweight<br/>Proxy"]
    G --> BE["<b>Behavioral</b><br/>communication and<br/>responsibility<br/><br/>Observer<br/>Strategy<br/>Interpreter<br/>Template Method<br/>Chain of Responsibility<br/>Command<br/>Iterator<br/>Mediator<br/>Memento<br/>State<br/>Visitor"]
```

*Figure 5: Classification of the GoF design patterns.*

**Other examples from the GoF classification**

- **Creational:** Abstract Factory, Builder, Prototype
- **Structural:** Bridge, Composite, Decorator, Flyweight, Proxy
- **Behavioral:** Interpreter, Template Method, Chain of Responsibility, Command, Iterator, Mediator, Memento, State, Visitor

**What the six main examples do (general descriptions)**

| Pattern | Category | Short description |
|---|---|---|
| Factory Method | Creational | Lets a class delegate the choice of which object to create to subclasses. |
| Singleton | Creational | Makes sure a class has only one instance and gives one access point to it. |
| Adapter | Structural | Converts the interface of a class into another interface that clients expect. |
| Facade | Structural | Gives one simple interface to a complex group of classes. |
| Observer | Behavioral | Notifies dependent objects automatically when an object changes state. |
| Strategy | Behavioral | Makes a family of algorithms interchangeable. |

### Suggested marking scheme

| Item | Marks |
|---|---|
| Correct identification of the three categories | 3 |
| Purpose of each category | 3 |
| Two correct examples for each category | 4 |
| **Total** | **10** |

[Back to top](#table-of-contents)

---

## Q6. User-Interface (UI) Design Principles

| Marks | Bloom's Level | CO Mapping |
|---|---|---|
| 10 | C2 Understand (Understanding) | CO2, CO5 |

### Question

Explain any five fundamental user-interface (UI) design principles.

### Answer

Fundamental UI design principles help make software interfaces easier and more effective for users. Five of them are explained below.

```mermaid
flowchart TB
    UI["<b>Good user-interface design</b>"] --> P1["1<br/>Learnability"]
    UI --> P2["2<br/>User<br/>familiarity"]
    UI --> P3["3<br/>Consistency"]
    UI --> P4["4<br/>Minimal<br/>surprise"]
    UI --> P5["5<br/>Recoverability"]
```

*Figure 6: Five fundamental UI design principles.*

| # | Principle | Explanation |
|---|---|---|
| 1 | **Learnability** | The software should be easy to learn so that users can start working with it quickly. |
| 2 | **User familiarity** | The interface should use terms and concepts that are familiar to the intended users and come from their experience. |
| 3 | **Consistency** | Similar operations should be activated in similar ways throughout the interface. |
| 4 | **Minimal surprise** | The behavior of the software should be predictable and should not surprise users. |
| 5 | **Recoverability** | The interface should help users recover from mistakes and errors. |

These principles improve usability and help users interact with software more comfortably and efficiently.

### Suggested marking scheme

| Item | Marks |
|---|---|
| Any five correct principles (1 mark each) | 5 |
| Clear explanation of each principle (1 mark each) | 5 |
| **Total** | **10** |

[Back to top](#table-of-contents)

---

## 5. Marks Verification

| Question | Marks |
|---|---|
| Q1 | 5 |
| Q2 | 5 |
| Q3 | 5 |
| Q4 | 5 |
| Q5 | 10 |
| Q6 | 10 |
| **Grand total** | **40** |

**Duration:** 1 hour  |  **Total marks:** 40  |  **Cognitive levels:** C1 (Remember / Knowledge) and C2 (Understand / Understanding) only.

---

## 6. References

1. Software Design lecture slides (*SoftEng-Design 155page.pdf*). Topics used include software design fundamentals and the design process; modularity, coupling and cohesion; software architecture and architectural styles; MVC architecture; design patterns and the GoF classification; and user-interface design principles.
2. Gamma, E., Helm, R., Johnson, R., & Vlissides, J. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1995. (Reference listed in the lecture slides.)

---

<div align="center">

*This README was prepared as an academic assignment. All content is based on the referenced lecture material.*

[Back to top](#table-of-contents)

</div>
