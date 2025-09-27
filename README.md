# Vribble - Scribble.io + Video Chat

## Table of Contents
- [Overview](#overview)
- [Functional Requirements](#functional-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [Architecture Overview](#architecture-overview)
- [Sequence Diagram](#sequence-diagram)
- [Tech Stack](#tech-stack)

## Overview
Collaborative drawing game like scribble.io but with additional features like video conferencing for enhanced multiplayer experience.

## Functional Requirements

### 2.1 User Management
- User registration and login (JWT-based authentication)
- Profile management (username, avatar, stats)
- Password reset via email (optional)

### 2.2 Game Mechanics
- Create and join game rooms
- Real-time drawing and guessing events
- Leaderboard display (per room and global)
- Game replay (store events for replay)

### 2.3 Real-Time Communication
- Broadcast drawing/guessing events to all players in the room via Redis Pub/Sub + WebSockets
- Optional video/audio chat using WebRTC and coturn STUN/TURN servers

### 2.4 Persistence
- Store user profiles, game sessions, events, and leaderboard in PostgreSQL
- Periodic snapshots of game state for replay purposes

### 2.5 API / Interfaces
**REST endpoints:**
- `/users/login`, `/users/register`, `/users/profile`
- `/rooms`, `/rooms/join`
- `/leaderboard`, `/replays/{room_id}`

**WebSocket:** real-time game events

**WebRTC signaling:** `/webrtc/signal` via WebSocket or REST

## Non-Functional Requirements

### 3.1 Performance
- Real-time latency for game events: <100ms
- Support concurrent players in multiple rooms (initial target: 500–1000 CCU)

### 3.2 Scalability
- Horizontally scalable WebSocketHandler + Redis
- GameService can scale independently per room shard

### 3.3 Reliability
- Redis Pub/Sub ensures event broadcast even if one WSHandler instance fails
- PostgreSQL replication for durability
- WebRTC fallback via TURN server in NAT/firewall scenarios

### 3.4 Security
- JWT authentication for all API/WebSocket connections
- Input validation for all game events
- Optional HTTPS/WSS for secure communication

### 3.5 Maintainability
- Microservice-friendly architecture (modular code for UserService, GameService, WebSocketHandler, WebRTCService)
- Clear separation of responsibilities for services

## Architecture Overview
The system follows a microservices architecture with the following components:

- **Client (Web/Mobile):** Connects via WebSocket and REST
- **API Gateway:** Routes requests to appropriate services
- **UserService:** Authentication & profiles
- **GameService:** Game rooms, logic, event validation
- **WebSocketHandler:** Real-time event broadcast
- **Redis Pub/Sub:** Event bus for room-based events
- **PostgreSQL:** Persistent storage for users, games, leaderboard
- **WebRTCService:** Handles signaling for video/audio chat
- **coturn:** STUN/TURN server for WebRTC NAT traversal

![Architecture Diagram](assets/diagram.png)

## Sequence Diagram
The following sequence diagram illustrates the flow of interactions between different components during a typical game session:

![Sequence Diagram](assets/sequenceDiagram.png)

## Tech Stack
- **Backend:** Golang (services), gRPC (internal communication optional)
- **Frontend:** React
- **Database:** PostgreSQL
- **Real-Time Events:** Redis Pub/Sub
- **Video Chat:** WebRTC + coturn STUN/TURN
- **Authentication:** JWT
