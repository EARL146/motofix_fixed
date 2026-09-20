# MotoFix Firebase

## Firebase Project

Project name:

Motofix

Project ID:

motofix-1e654

## Firebase Services

### Firebase Hosting

Production frontend:

https://motofix-1e654.web.app

Purpose:

Hosts the MotoFix frontend.

### Firebase Firestore

Purpose:

Stores MotoFix application data.

The project is being migrated from the previous SQL/MySQL/TiDB database to Firestore.

### Firebase Authentication

Authentication may be used for Firebase-based user authentication when implemented.

## Backend

The MotoFix backend runs on Render:

https://motofix-fixed.onrender.com

The backend should use the Firebase Admin SDK to securely communicate with Firestore.

## Architecture

```text
User
  ↓
Firebase Hosting
  ↓
MotoFix Frontend
  ↓
Render
  ↓
Node.js / Express
  ↓
Firebase Admin SDK
  ↓
Firestore
