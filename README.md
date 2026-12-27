# 🤖 AI Talk Circuit

[🚀 Live Demo](https://talk-circuit.vercel.app/) | [📦 GitHub Repo](https://github.com/Aman-Puskar/MyChat)

**AI Talk Circuit** is a full-stack, real-time chat application with end-to-end encryption and an integrated AI chatbot. Inspired by modern messaging apps like WhatsApp and Telegram, it provides secure, private messaging built entirely from scratch using React, Spring Boot, WebSocket, and MongoDB.

---

## 🌟 Features

- 🔐 **End-to-End Encryption**  
  All messages are encrypted before transmission and decrypted only by the receiver.

- 📡 **Real-Time Chat**  
  Instant messaging using STOMP over WebSocket (SockJS).

- 🤖 **AI Chatbot in Chat**  
  Ask the AI to summarize the ongoing conversation or answer questions while you're in a discussion — right inside the chat page.

- 🧑‍🤝‍🧑 **Room-Based Access**  
  Only approved users by the room creator can chat in a room.

- 👥 **Room Member Count**  
  See how many members are currently in the room at a glance.

- 🔔 **Join / Leave Notifications**  
  Get notified in real time when a user joins or leaves the room.

- 🟢 **Online/Offline Status**  
  Real-time user presence system with seamless logout handling.

- ✍️ **Typing Indicator**  
  Know when someone is typing in your room.

- 😄 **Emoji Picker**  
  Send expressive messages using a built-in emoji selector.

- 🔐 **User Authentication**  
  Login & signup with Spring Security.

---

## 🧱 Tech Stack

### Frontend
- ⚛️ React (with Vite)
- 🎨 Tailwind CSS
- 📦 Axios
- 🧠 Context API
- 🎭 Emoji Picker

### Backend
- ☕ Spring Boot
- 🔐 Spring Security
- 🔄 STOMP + WebSocket + SockJS
- 🍃 MongoDB (Spring Data)
- 🤖 AI Chatbot (LLM-powered)

---

## 🛠️ Getting Started

### 📥 Clone the Repo

```bash
git clone https://github.com/Aman-Puskar/MyChat
