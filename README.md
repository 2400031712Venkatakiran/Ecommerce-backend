# E-Commerce Backend

A Python backend project modelling common e-commerce entities and request schemas.

## Overview

The repository contains SQLAlchemy models for users, categories, products, carts, cart items, wishlists, orders, order items, coupons, payments, and reviews. It also includes Pydantic schemas for user, product, cart, order, coupon, payment, and review operations, plus an authentication helper module.

## Technologies

- Python
- SQLAlchemy (async engine setup)
- Pydantic
- JWT utilities
- Passlib password hashing

## Project structure

```text
.
├── app/
│   ├── auth.py
│   ├── database.py
│   ├── model.py
│   └── schema.py
└── run.py
```

## Setup

Create a Python 3 virtual environment and install the runtime libraries used by the source:

```bash
pip install fastapi uvicorn sqlalchemy python-jose passlib[bcrypt] aiosqlite
```

The final database driver depends on the database URL you choose.

## Configuration

The current database URL is empty, and the authentication helper references signing configuration that is not defined in the inspected module. Configure database and JWT settings through environment variables before running the application. Do not commit credentials or local `.env` files.

## Development status

The repository currently shows data models, schemas, and authentication utilities. The inspected root does not yet establish a complete, runnable API route layer. Treat it as an in-progress backend project rather than a finished e-commerce service.

## Suggested next steps

- Add route modules and service-layer operations.
- Complete configuration using environment-based secrets.
- Validate model/schema field consistency and relationship mappings.
- Add migrations, tests, and reproducible setup instructions.
- Document endpoints only after implementing and verifying them.

## Learning outcomes

E-commerce domain modelling, relational relationships, schema design, async SQLAlchemy configuration, and password/JWT concepts.