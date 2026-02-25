🚀 AI-Powered Smart Task Manager

An intelligent dependency-aware task management system built using Java, Spring Boot, MySQL, and OpenAI API.

This project combines Graph Algorithms + Artificial Intelligence + REST Architecture to solve real-world workflow execution problems.

📌 Overview

Traditional task managers only store tasks.
This system goes further by:

Modeling tasks as a Directed Graph

Applying Topological Sorting (Kahn’s Algorithm)

Detecting Circular Dependencies

Using OpenAI API for intelligent task priority prediction

Providing a modern interactive UI

It is designed using production-level backend architecture practices.

🧠 Core Concepts Used
1️⃣ Graph Theory

Each task is treated as a node.
Dependencies are represented as directed edges.

If Task B depends on Task A:
A → B

This allows safe execution ordering.

2️⃣ Topological Sorting (Kahn’s Algorithm)

Used to determine a valid execution sequence.

Time Complexity:

O(V + E)

Where:

V = Number of tasks

E = Number of dependencies

3️⃣ Cycle Detection

If tasks form a cycle:

Task A → Task B → Task C → Task A

Execution becomes impossible.

The system automatically detects and prevents this.

4️⃣ AI-Based Priority Prediction

The application integrates OpenAI API to analyze task descriptions and automatically assign priority:

1 → High

2 → Medium

3 → Low

This removes manual priority bias.

🏗 System Architecture

Client (HTML/CSS/JS)
↓
Spring Boot REST Controller
↓
Service Layer

Graph Logic

AI Integration
↓
Repository Layer
↓
MySQL Database
↓
OpenAI API

This layered design ensures:

Separation of concerns

Scalability

Maintainability

Easy testing

🛠 Tech Stack

Java 17

Spring Boot

MySQL

OpenAI API

Maven

Git & GitHub

HTML / CSS / JavaScript

✨ Features

✔ Create, update, delete tasks
✔ Add dependencies between tasks
✔ Automatic execution order generation
✔ Circular dependency detection popup
✔ AI priority prediction
✔ AI chat assistant integration
✔ Dark / Light mode toggle
✔ Modern Glassmorphism UI
✔ Maven-based automated build
✔ Version-controlled development

⚙️ Setup Instructions
1️⃣ Clone Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2️⃣ Configure Database

Create MySQL database:

CREATE DATABASE smarttaskmanager;

Update application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/smarttaskmanager
spring.datasource.username=your_username
spring.datasource.password=your_password
3️⃣ Add OpenAI API Key

Add in application.properties:

openai.api.key=YOUR_API_KEY

⚠️ Never push this file to GitHub.
Use environment variables in production.

4️⃣ Run the Application
mvn spring-boot:run

Application runs at:

http://localhost:8080
📂 Project Structure
src/main/java
 ├── controller
 ├── service
 │     ├── GraphService
 │     ├── AiService
 ├── repository
 ├── model
src/main/resources
 ├── static
 ├── templates
 ├── application.properties
📊 Real-World Use Case

This system can be used in:

Project management platforms

CI/CD pipeline scheduling

Microservice dependency resolution

Enterprise workflow automation

DevOps task orchestration

🚀 Future Improvements

JWT Authentication

Role-Based Access Control

Docker Deployment

Kubernetes Scaling

Graph Visualization Dashboard

Microservices Architecture

🎯 Resume Description

Designed and developed an AI-powered task execution engine using graph algorithms and OpenAI API. Implemented Topological Sorting and cycle detection in a Spring Boot backend with MySQL persistence and RESTful architecture.

👨‍💻 Author

Your Name
Computer Science Student

📜 License

This project is for academic and demonstration purposes.
