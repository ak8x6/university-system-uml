# 🏛️ University Management System - Architecture & Design

[![Author](https://img.shields.io/badge/Author-Ahmad%20Kassem-blue.svg)](https://github.com/ak8x6)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Design Strategy](https://img.shields.io/badge/Design-UML%20%7C%20OOAD-success.svg)](#)

## 📌 Project Overview

This repository contains the comprehensive systems analysis and object-oriented architecture for a University Management System. Developed as a Software Engineering project, it maps out complex system requirements, actor privileges, data flows, and state management prior to the implementation phase.

## 🛠️ Tools & Technologies Used

- **Visual Paradigm:** Utilized for modeling and generating industry-standard architectural diagrams.
- **UML 2.0:** Applied for robust structural and behavioral system modeling.
- **Core Concepts:** Object-Oriented Design (OOD), entity encapsulation, role-based access control (RBAC), and relational data mapping.

---

## 📐 System Architecture Models

### 1. Class Diagram (Structural View)

Establishes the foundational data structures, object relations, and method definitions. The system utilizes a central `UniversitySystem` class as a controller to orchestrate interactions between entities such as `RegisteredStudent`, `Admin`, `Course`, and `Transcript`.

- **Technical Highlights:** Implements strict multiplicity (one-to-many and many-to-many relationships) and utilizes data structures like Maps for transcript grading schemas.

![Class Diagram](Diagrams/class-diagram.png)

### 2. Sequence Diagram (Behavioral View)

Maps the precise backend communication flow for the `clickForgetPassword()` use case.

- **Technical Highlights:** Details the chronological sequence of method calls, database verification (`checkIfExist(email)`), state changes, and feedback loops, demonstrating a secure approach to handling sensitive user input.

![Sequence Diagram](Diagrams/password-sequence-diagram.png)

### 3. Use Case Diagram (Functional View)

Defines the system boundaries and the explicit operational privileges of all system actors: `New Student`, `Registered Student`, `Admin`, `Payment Office`, and the automated `Database` system.

- **Technical Highlights:** Clearly separates modular functionalities (e.g., transcript management vs. system administration) utilizing `<<include>>` and `<<extend>>` stereotyping to handle complex, conditional process flows.

![Use Case Diagram](Diagrams/system-use-case.png)

---

## 📂 Repository Structure

- **`/Diagrams`**: Contains high-resolution graphical exports of all UML models.
- **`/source files`**: Contains the original `.vpp` (Visual Paradigm) project file for full architectural exploration.

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
© 2025 Ahmad Kassem.
