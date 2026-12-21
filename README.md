# DineDesk — Restaurant Ordering Platform

A beginner-friendly Next.js restaurant ordering demo with PostgreSQL and Prisma.

## Features
- Responsive restaurant menu with category filters
- Shopping basket and order placement
- Customer details capture
- Table reservation form
- PostgreSQL persistence for orders and reservations
- REST endpoints for order and reservation listing/creation

## Requirements
Node.js 20+ and PostgreSQL 14+.

## Run in VS Code
1. Clone: `git clone https://github.com/arunkrishna1602-cloud/CodSoft-task-2.git`
2. Open the folder in VS Code and run `npm install`.
3. Create a PostgreSQL database named `dinedesk`.
4. Copy `.env.example` to `.env` and set your PostgreSQL password.
5. Run `npx prisma generate`.
6. Run `npx prisma migrate dev --name init`.
7. Run `npm run dev` and visit http://localhost:3000.

## API
- GET/POST `/api/orders`
- GET/POST `/api/reservations`

## Demo limitations
This is an ordering and reservation MVP. Payment processing, authentication, table availability scheduling, kitchen/admin dashboards, order status updates and production security are not implemented. No real payment is collected.
