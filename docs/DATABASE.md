# MotoFix Database

## Current Database

Firebase Firestore

## Purpose

Stores MotoFix application data such as:

- Users
- Products
- Orders
- Order items
- Cart
- Addresses
- Mechanics
- Reviews
- Favorites
- Notifications

## Important

The existing MotoFix backend was originally designed around SQL/MySQL/TiDB.

The project is being migrated toward Firebase Firestore.

## Rule for Copilot

Before changing database-related code:

1. Inspect the existing database structure.
2. Check the related API route.
3. Preserve existing application behavior.
4. Do not delete existing data.
5. Do not create duplicate collections or fields unnecessarily.
6. Use Firebase Admin SDK for server-side Firestore access.

## Database Migration Goal

Frontend
→ Render API
→ Node.js / Express
→ Firebase Admin SDK
→ Firestore
