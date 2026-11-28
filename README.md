# EcoBite — Individual ITPE101 Project

A food barcode lookup and nutrition education app inspired by the modular API approach of PetPalShop.

## Stack
React + Vite frontend; Node.js + Express REST API; MySQL; JWT + bcrypt; Gemini AI; Open Food Facts; Swagger UI.

## Features
- Register and sign in
- Search foods and look up products by barcode
- Display available nutrition facts per 100 g
- AI explanations grounded in returned food data, with fallback
- Personal food diary
- Admin food-record management
- Swagger API documentation

## Setup
1. Install Node.js 20+ and MySQL/MariaDB.
2. Run `database/ecobite_db.sql` in MySQL.
3. Copy `.env.example` to `.env` and configure database credentials and JWT_SECRET.
4. Run `npm install`, then `npm run seed`, then `npm run dev`.
5. In another terminal: `cd frontend && npm install && npm run dev`.
6. Open http://localhost:5173; Swagger is at http://localhost:3000/api-docs.

Demo admin: admin@ecobite.local / ChangeMe123! Change this immediately.

## Important
Nutrition values may be incomplete or outdated. Missing values are shown as unavailable, not guessed. Always check package labels for allergen information. AI explanations are educational, not medical advice. This starter still needs automated integration tests, deployment, privacy review, and verification before final submission.
