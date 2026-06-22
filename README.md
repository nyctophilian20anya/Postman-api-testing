# Fake Store API Testing - Postman Collection
## Overview
API test suite for Fake Store API covering Auth, Products, Cart and Users modules.
## Tech Stack
- Postman
- Newman CLI
- Fake Store API (https://fakestoreapi.com)
## Collection Structure
- Auth - Login, Token Generation
- Products - CRUD Operations
- Cart - Add, Get Cart
- Users - Get All, Get Single User
## How to Run
1. Import FakeStore-Collection.json in Postman
2. Import FakeStore-Env.json as environment
3. Run via Newman: newman run FakeStore-Collection.json -e FakeStore-Env.json
