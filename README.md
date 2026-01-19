# 🚀 Real-Time Chat Application – Microservices Backend

<p align="center">
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg" width="60" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" width="60" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/kubernetes/kubernetes-plain.svg" width="60" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" width="60" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original.svg" width="60" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original.svg" width="60" />
  <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/apachekafka/apachekafka-original.svg" width="60" />
</p>

A **scalable, production-ready Real-Time Chat Application backend** built using **Node.js microservices**, **Docker**, **Kubernetes**, and **event-driven architecture with Kafka**. Designed to handle **high concurrency**, **low latency**, and **horizontal scaling**.

---

## 📌 Key Features

- 🔐 JWT-based Authentication
- 💬 One-to-One & Group Chat
- ⚡ Real-time Messaging (WebSockets)
- 🟢 Online / Offline Presence
- 🔔 Push Notifications
- 📦 Media Upload Support
- 📈 Horizontally Scalable Microservices

---

## 🧩 System Architecture

```
Client (Web / Mobile)
        ↓
    API Gateway
        ↓
------------------------------------------------
| Auth | User | Chat | Message | Presence |
------------------------------------------------
        ↓
   Event Bus (Kafka / Redis Streams)
        ↓
------------------------------------
| Notification | Media | Analytics |
------------------------------------
        ↓
     Databases & Cache
```

---

## 🛠️ Technology Stack

### 🧠 Backend
- **Node.js** (NestJS Framework)
- **REST APIs & WebSockets (Socket.IO)**
- **Microservices Architecture**

### 🐳 Containerization & Orchestration
- **Docker** – Containerized services
- **Kubernetes** – Service orchestration
- **Helm** – Kubernetes deployments
- **NGINX Ingress** – Traffic routing

### 🔄 Messaging & Events
- **Apache Kafka** – Event-driven communication
- **Redis Pub/Sub** – Real-time state sync

### 🗄 Databases
| Purpose | Technology |
|-------|-----------|
| Authentication & Users | PostgreSQL |
| Messages | MongoDB |
| Presence & Cache | Redis |
| Events | Kafka |

---

## 🧠 Microservices Overview

### 1️⃣ API Gateway
- Request routing
- Authentication validation
- Rate limiting

### 2️⃣ Auth Service
- User login & registration
- JWT & refresh tokens

### 3️⃣ User Service
- Profile management
- Account settings

### 4️⃣ Chat Service
- Chat room creation
- Group management

### 5️⃣ Message Service
- Message persistence
- Read receipts

### 6️⃣ Real-Time Gateway
- WebSocket connections
- Typing indicators

### 7️⃣ Presence Service
- Online / Offline status
- Last seen tracking

### 8️⃣ Notification Service
- Push notifications (FCM)
- Offline alerts

---

## 📁 Project Structure

```
chat-backend/
 ├── api-gateway/
 ├── auth-service/
 ├── user-service/
 ├── chat-service/
 ├── message-service/
 ├── notification-service/
 ├── docker-compose.yml
 ├── k8s/
 └── README.md
```

---

## 🧪 Testing

- Unit Tests: **Jest**
- Integration Tests: **Supertest**
- Load Testing: **k6**
- WebSocket Testing: **Artillery**

---

## 📦 Deployment Flow

1. Build Docker images
2. Push images to registry
3. Deploy via Kubernetes manifests / Helm
4. Expose services using Ingress

---

## 📈 Scalability & Best Practices

- Stateless services
- Database per service
- Horizontal Pod Autoscaling
- Event-driven communication
- Redis for shared state

---

## 🔮 Future Enhancements

- End-to-End Encryption (E2EE)
- Message reactions & threads
- Voice & video signaling
- Multi-device sync

---

## 👨‍💻 Author

**Isuru Sandalanka**  
Backend Engineer | Node.js | Microservices | Kubernetes

---

⭐ If you find this project useful, don’t forget to star the repository!

