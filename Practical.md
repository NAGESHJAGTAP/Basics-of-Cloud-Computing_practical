

# Q1. Smart Traffic System

## 1. Scenario

A smart traffic system is a city-wide intelligent solution that uses IoT devices and AI to manage traffic efficiently.

It includes:

* Live traffic monitoring using cameras and sensors
* AI-based traffic signal control
* Real-time congestion alerts
* Centralized dashboards for authorities

---

## 2. Constraints

* Massive real-time data from sensors, cameras, GPS
* Low latency required (decisions in milliseconds)
* Cost constraints (limited infrastructure budget)
* 24/7 availability (system must always run)

---

## 3. Proposed Architecture (High-Level)

### Step 1: Data Collection (IoT Layer)

* Traffic cameras, vehicle sensors, GPS devices
* Collect data like vehicle count, speed, congestion

### Step 2: Edge Processing

* Local processing near traffic signals
* Quick decisions (e.g., signal timing changes)
* Reduces latency

### Step 3: Data Streaming

* Use event streaming system (Kafka)
* Continuous flow of traffic data

### Step 4: Cloud Processing

* Store and analyze large-scale data
* Run AI/ML models for prediction
* Generate insights and alerts

### Step 5: Dashboard & Alerts

* Admin dashboard for traffic control
* Real-time alerts (accidents, congestion)

---

## 4. Real-Time Pipeline Design

Sensors → Edge Devices → Message Queue (Kafka) → Stream Processing (Spark/Flink) → Cloud Storage → Dashboard & APIs

---

## 5. Edge vs Cloud

| Feature    | Edge Computing | Cloud Computing |
| ---------- | -------------- | --------------- |
| Latency    | Very low       | Higher          |
| Processing | Limited        | High power      |
| Use Case   | Signal control | Analytics & ML  |

**Decision:**

* Edge → real-time decisions
* Cloud → analytics & storage

---

## 6. Scalability

* Microservices architecture
* Auto-scaling cloud services
* Distributed processing

---

## 7. Event-Driven System

System reacts to:

* Traffic congestion
* Accidents
* Signal failures

Uses Kafka / RabbitMQ

---

## 8. Fault Tolerance

* Data replication
* Backup servers
* Failover mechanisms
* Monitoring & logging

---

## 9. IoT Integration

* Devices connected via MQTT / HTTP
* Continuous streaming
* Device management system

---

# Q2. Collaborative Coding Platform

## 1. Scenario

A collaborative coding platform allows users to:

* Write and execute code online
* Participate in coding contests
* Do pair programming
* Get real-time feedback

Examples: HackerRank, Codeforces

---

## 2. Constraints

* Secure code execution
* High concurrency
* Multi-language support
* Low latency

---

## 3. High-Level Architecture

### Frontend

* Code editor UI
* Leaderboard & results
* WebSockets for real-time features

### API Layer

* Handles requests
* Authentication & authorization

### Code Execution System

* Receives code
* Sends to execution engine

### Execution Engine

* Runs code in isolated containers
* Returns output safely

### Database

* Stores users, submissions, results
* Contest and leaderboard data

---

## 4. Secure Code Execution

* Use Docker containers
* Each execution is isolated

Apply:

* CPU & memory limits
* Time limits
* No host access

---

## 5. Contest Infrastructure

* Problem service
* Submission service
* Judging service
* Leaderboard service

---

## 6. Real-Time Features

Use WebSockets:

* Pair programming
* Live contest updates
* Instant feedback

---

## 7. Scalability

* Microservices architecture
* Auto-scaling containers
* Queue system (Kafka/RabbitMQ)

---

## 8. Load Balancing

* Distribute traffic across servers
* Use Nginx / cloud load balancer

---

## 9. Fault Tolerance

* Retry failed executions
* Backup and replication
* Monitoring

---

## 10. Technology Stack

* Frontend: React
* Backend: Spring Boot / Node.js
* Containers: Docker
* Orchestration: Kubernetes
* Database: MySQL / MongoDB

---

