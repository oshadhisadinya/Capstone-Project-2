# Smart Client Portal

A centralized, secure web-based platform for a Software & IoT company to manage client projects, IoT devices, support tickets, and financial records.

## Tech Stack
- **Frontend:** React 18 + Next.js 14 + TypeScript + Tailwind CSS
- **Backend:** Node.js + NestJS + TypeScript
- **Database:** PostgreSQL 16 + Prisma ORM
- **Cache:** Redis
- **Storage:** MinIO (S3-compatible)
- **Real-time:** Socket.IO
- **Containerization:** Docker + Docker Compose

## Quick Start
```bash
# Clone the repository
git clone https://github.com/oshadhisadinya/Capstone-Project-2.git
cd smart-client-portal

# Copy environment variables
cp .env.example .env

# Start all services
docker-compose up -d

# Access the application
# Frontend: http://localhost:3000
# Backend API: http://localhost:4000
# MinIO Console: http://localhost:9001
