TODO PHASE 5 Event-Driven Task Management System
====================================

A production-ready backend built with FastAPI, Kafka, WebSockets, and
Kubernetes. Designed for scalability, real-time communication, and
modern cloud-native deployments.

  --------------------
  PROJECT HIGHLIGHTS
  --------------------

Core Capabilities

• JWT-based authentication with bcrypt password hashing • Full Task CRUD
operations with priority management • Recurring task scheduling (daily,
weekly, monthly, custom) • Real-time updates using WebSockets •
Event-driven architecture powered by Kafka

Production-Ready Features

• SQLite (development) and PostgreSQL (production) support • Kafka
producer & consumer with idempotent processing • User-specific WebSocket
broadcasting • Docker multi-stage secure builds • Kubernetes deployment
with Helm charts & HPA • Optimized database connection pooling

  ------------
  TECH STACK
  ------------

Backend: FastAPI Database: PostgreSQL / SQLite Event Streaming: Apache
Kafka ORM: SQLAlchemy Auth: JWT + bcrypt Containerization: Docker
Orchestration: Kubernetes Frontend (optional): Next.js

  -------------------
  QUICK START GUIDE
  -------------------

1)  Install Dependencies pip install -r requirements_kafka.txt

2)  Configure Environment Copy .env.example to .env For production set:
    ENVIRONMENT=production
    DATABASE_URL=postgresql://user:pass@localhost:5432/todo_phase5

3)  Run Application Development: uvicorn main:app –reload

    Production: uvicorn main:app –host 0.0.0.0 –port 8000

4)  Access API Swagger Docs: http://localhost:8000/docs Health Check:
    http://localhost:8000/health

  ------------------
  DATABASE OPTIONS
  ------------------

SQLite (Default - Development) No setup required. Database file:
./todo.db

PostgreSQL (Production) Docker Example: docker run -d –name
postgres-todo
-e POSTGRES_USER=todouser
-e POSTGRES_PASSWORD=todopass123
-e POSTGRES_DB=todo_phase5
-p 5432:5432 postgres:15-alpine

  ---------------
  API ENDPOINTS
  ---------------

Authentication POST /api/auth/register POST /api/auth/login

Tasks GET /api/tasks POST /api/tasks GET /api/tasks/{id} PUT
/api/tasks/{id} DELETE /api/tasks/{id} POST /api/tasks/{id}/complete

Recurring Tasks GET /api/recurring POST /api/recurring PUT
/api/recurring/{id} DELETE /api/recurring/{id}

WebSocket WS /ws/tasks?token={jwt}

  --------------------
  DEPLOYMENT OPTIONS
  --------------------

Docker: docker build -t todo-phase5-backend . docker run -p 8000:8000
todo-phase5-backend

Kubernetes: helm install todo-phase5-app helm/todo-phase5 -n todo-phase5

  -------------------
  SECURITY FEATURES
  -------------------

• Secure JWT authentication • Password hashing with bcrypt • Non-root
Docker containers • Kubernetes security contexts • CORS configuration •
SQL injection protection via ORM • Environment-based secret management

  ----------------------------
  PROJECT STRUCTURE OVERVIEW
  ----------------------------

main.py - Application entry point database.py - DB configuration
models.py - ORM models schemas.py - Pydantic schemas auth_utils.py -
Authentication logic routers/ - API routes events.py - Event system
kafka_service.py - Kafka integration websocket_manager.py - WebSocket
manager kubernetes/ - Deployment manifests helm/ - Helm charts
frontend/ - Next.js client docs/ - Documentation

  -------------------
  WHY THIS PROJECT?
  -------------------

This system demonstrates: • Microservice-ready architecture • Real-time
communication patterns • Event-driven scalability • Cloud-native
deployment practices • Production-grade backend engineering

------------------------------------------------------------------------

Built for scalable, modern task management systems. Fast. Reliable.
Event-Driven.
"# hacathon-2-phase-5" 
"# hacathon-2-phase-5" 
