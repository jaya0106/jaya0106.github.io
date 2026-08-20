# eCommerce Full-Stack Application

A responsive, full-stack e-commerce web app with role-based authentication, dynamic product data, and a complete CRUD backend — built during a full-stack developer internship.

## Overview

This project covers the full slice of an e-commerce application: a component-driven React frontend, secured authentication and authorization, and an Express/MongoDB backend handling the core data layer. It was built to practice shipping production-style features rather than isolated tutorial exercises — real API integration, real auth flows, and reusable UI.

## Features

- **20+ reusable, responsive UI components** built with React.js and Tailwind CSS, cutting down redundant code across the app
- **Dynamic product listing and product detail views**, backed by live API data rather than static mock data
- **Shopping cart functionality** with real-time updates
- **JWT-based authentication** with **role-based authorization**, separating user and admin access flows
- **4–5 full CRUD modules** (products, users, orders, etc.) powering the app's data layer
- **3 REST APIs integrated via Axios** for real-time dynamic rendering across key views

## Tech stack

**Frontend:** React.js, Tailwind CSS
**Backend:** Node.js, Express.js
**Database:** MongoDB
**Auth:** JWT (JSON Web Tokens), role-based access control
**API layer:** REST APIs, Axios

## Architecture

```
client/        → React frontend, component library, Tailwind styling
server/        → Express.js REST API, route handlers
server/models/ → MongoDB schemas
server/middleware/ → JWT auth & role-based access checks
```

*(Adjust the tree above to match your actual folder structure before publishing.)*

## Getting started

```bash
# clone the repo
git clone https://github.com/jaya0106/ecommerce-fullstack-design.git
cd ecommerce-fullstack-design

# install dependencies (client and server)
cd client && npm install
cd ../server && npm install

# add environment variables (Mongo URI, JWT secret) to server/.env

# run the app
cd server && npm run dev
cd ../client && npm start
```

*(Update commands above to match your actual scripts if they differ.)*

## My role

I built the frontend component library and API integration layer, implemented the authentication and authorization flows, and developed the CRUD modules powering the backend data layer — as part of a full-stack developer internship at DevelopersHub.co.

## Status

Internship project, 2025. Actively used as a portfolio reference for full-stack development skills.
