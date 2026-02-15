# Design Document: AI Rural Market Link Platform

## Overview

The AI Rural Market Link Platform is a cloud-native, serverless application built entirely on AWS services that connects farmers directly with buyers while providing AI-powered market intelligence. The system architecture follows microservices principles with event-driven communication, leveraging AWS Lambda for compute, API Gateway for API management, DynamoDB for data persistence, SageMaker for ML model training and inference, and Amazon Lex for conversational interfaces.

The platform consists of five major subsystems:

1. **User Management & Authentication**: Handles registration, authentication, and profile management
2. **Marketplace Core**: Manages crop listings, search, and transactions
3. **AI Intelligence Engine**: Provides price predictions, demand forecasts, and market recommendations
4. **Logistics Optimizer**: Calculates optimal transport routes
5. **Conversational Interface**: Multilingual chatbot for natural language interaction

The architecture is designed for high scalability, supporting 100,000+ users with automatic scaling, sub-2-second response times, and 99.5% uptime. All components are serverless, minimizing operational overhead and enabling pay-per-use cost optimization.

## Architecture

### High-Level System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Client Layer                                 │
│  ┌──────────────────┐              ┌──────────────────┐            │
│  │  Mobile App      │              │   Web App        │            │
│  │  (React Native)  │              │   (React)        │            │
│  └────────┬─────────┘              └────────┬─────────┘            │
└───────────┼──────────────────────────────────┼──────────────────────┘
            │                                  │
            └──────────────┬───────────────────┘
                           │ HTTPS
                           ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      API Gateway Layer                               │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Amazon API Gateway (REST APIs)                              │  │
│  │  - Authentication & Authorization                            │  │
│  │  - Rate Limiting & Throttling                                │  │
│  │  - Request Validation                                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
└───────────────────────────┬─────────────────────────────────────────┘
                            │
            ┌───────────────┼───────────────┐
            │               │               │
            ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    Application Services Layer                        │
│                                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │   User       │  │  Marketplace │  │  Transaction │             │
│  │   Service    │  │   Service    │  │   Service    │             │
│  │  (Lambda)    │  │  (Lambda)    │  │  (Lambda)    │             │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘             │
│         │                  │                  │                      │
│  ┌──────┴──────────────────┴──────────────────┴───────┐            │
│  │           Amazon DynamoDB (NoSQL Database)         │            │
│  │  - Users Table                                     │            │
│  │  - CropListings Table                              │            │
│  │  - Transactions Table                              │            │
│  │  - Predictions Cache Table                         │            │
│  └────────────────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    AI/ML Intelligence Layer                          │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │              Amazon SageMaker                                 │  │
│  │  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐ │  │
│  │  │ Price Predictor│  │ Demand         │  │ Market         │ │  │
│  │  │ Endpoint       │  │ Forecaster     │  │ Recommender    │ │  │
│  │  │ (LSTM/XGBoost) │  │ Endpoint       │  │ Endpoint       │ │  │
│  │  └────────────────┘  └────────────────┘  └────────────────┘ │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                                                                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  ML Pipeline (SageMaker Pipelines)                           │  │
│  │  - Data Preprocessing                                        │  │
│  │  - Model Training                                            │  │
│  │  - Model Evaluation                                          │  │
│  │  - Model Deployment                                          │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                  Conversational Interface Layer                      │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Amazon Lex (Chatbot)                                        │  │
│  │  - Intent Recognition                                        │  │
│  │  - Entity Extraction                                         │  │
│  │  - Multilingual Support (6 languages)                        │  │
│  │  - Lambda Integration for Fulfillment                        │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                    External Integration Layer                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  Weather API │  │  Mandi Price │  │  Maps API    │             │
│  │  Integration │  │  API         │  │  (Routes)    │             │
│  │  (Lambda)    │  │  (Lambda)    │  │  (Lambda)    │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      Storage & Data Layer                            │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  Amazon S3                                                   │  │
│  │  - Crop Images                                               │  │
│  │  - ML Training Data                                          │  │
│  │  - Model Artifacts                                           │  │
│  │  - External Data Cache                                       │  │
│  │  - Logs & Backups                                            │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                  Monitoring & Observability Layer                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  CloudWatch  │  │  CloudWatch  │  │  AWS X-Ray   │             │
│  │  Logs        │  │  Metrics     │  │  (Tracing)   │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

### Architecture Principles

1. **Serverless-First**: All compute uses Lambda functions for automatic scaling and cost optimization
2. **Event-Driven**: Services communicate through asynchronous events where appropriate
3. **API-Centric**: All functionality exposed through well-defined REST APIs
4. **Data Isolation**: Each service owns its data with no direct database sharing
5. **Security by Design**: Encryption at rest and in transit, IAM-based access control
6. **Observability**: Comprehensive logging, metrics, and tracing for all components

## Components and Interfaces

### 1. User Management Service

**Responsibility**: Handle user registration, authentication, profile management, and session management.

**Technology Stack**:
- AWS Lambda (Node.js 18.x runtime)
- Amazon Cognito (optional for advanced auth features)
- DynamoDB for user data storage
- bcrypt for password hashing

**Key Functions**:
- `registerUser(userData)`: Creates new user account with validation
- `authenticateUser(phone, password)`: Validates credentials and issues JWT token
- `getUserProfile(userId)`: Retrieves user profile information
- `updateUserProfile(userId, updates)`: Updates user profile data
- `resetPassword(phone)`: Initiates password reset flow

**API Endpoints**:
- `POST /api/v1/auth/register` - Register new user
- `POST /api/v1/auth/login` - Authenticate user
- `GET /api/v1/users/{userId}` - Get user profile
- `PUT /api/v1/users/{userId}` - Update user profile
- `POST /api/v1/auth/reset-password` - Reset password

**Data Model**: See Users Table schema in Data Models section

**Security**:
- Passwords hashed with bcrypt (cost factor 12)
- JWT tokens with 24-hour expiration
- Rate limiting: 5 login attempts per 15 minutes per phone number

### 2. Marketplace Service

**Responsibility**: Manage crop listings, search functionality, and buyer discovery.

**Technology Stack**:
- AWS Lambda (Python 3.11 runtime)
- DynamoDB with Global Secondary Indexes for search
- S3 for image storage
- Lambda Layer for image processing (Pillow)

**Key Functions**:
- `createListing(farmerId, cropData)`: Creates new crop listing with validation
- `updateListing(listingId, updates)`: Updates existing listing
- `deleteListing(listingId)`: Soft-deletes listing
- `searchListings(filters)`: Searches listings with pagination
- `getListingDetails(listingId)`: Retrieves full listing details
- `uploadCropImage(listingId, imageData)`: Processes and stores crop images

**API Endpoints**:
- `POST /api/v1/listings` - Create crop listing
- `GET /api/v1/listings/{listingId}` - Get listing details
- `PUT /api/v1/listings/{listingId}` - Update listing
- `DELETE /api/v1/listings/{listingId}` - Delete listing
- `GET /api/v1/listings/search` - Search listings with filters
- `POST /api/v1/listings/{listingId}/images` - Upload crop image

**Search Implementation**:
- DynamoDB GSI on cropType, location, and createdAt
- Composite key pattern for efficient filtering
- Pagination using LastEvaluatedKey pattern
- Maximum 20 results per page

**Image Processing**:
- Automatic compression to max 800x600 pixels
- JPEG format with 85% quality
- Thumbnail generation (200x200 pixels)
- S3 storage with public-read ACL for images

### 3. Transaction Service

**Responsibility**: Manage buyer-farmer transactions, negotiations, and transaction lifecycle.

**Technology Stack**:
- AWS Lambda (Python 3.11 runtime)
- DynamoDB for transaction storage
- SNS for notifications
- EventBridge for transaction state changes

**Key Functions**:
- `initiateTransaction(buyerId, listingId, offerPrice)`: Creates new transaction
- `acceptTransaction(transactionId, farmerId)`: Farmer accepts buyer offer
- `rejectTransaction(transactionId, farmerId)`: Farmer rejects buyer offer
- `negotiatePrice(transactionId, userId, newPrice)`: Updates offer price
- `completeTransaction(transactionId)`: Marks transaction as completed
- `getTransactionHistory(userId)`: Retrieves user's transaction history

**API Endpoints**:
- `POST /api/v1/transactions` - Initiate transaction
- `GET /api/v1/transactions/{transactionId}` - Get transaction details
- `PUT /api/v1/transactions/{transactionId}/accept` - Accept transaction
- `PUT /api/v1/transactions/{transactionId}/reject` - Reject transaction
- `PUT /api/v1/transactions/{transactionId}/negotiate` - Negotiate price
- `PUT /api/v1/transactions/{transactionId}/complete` - Complete transaction
- `GET /api/v1/users/{userId}/transactions` - Get transaction history

**Transaction State Machine**:
```
Pending → Accepted → Completed
   ↓
Rejected
```

**Notification Strategy**:
- SNS topics for transaction events
- Email/SMS notifications for state changes
- Push notifications via mobile app

### 4. Price Prediction Service

**Responsibility**: Provide crop price predictions using ML models.

**Technology Stack**:
- AWS Lambda (Python 3.11 runtime)
- SageMaker Endpoint for model inference
- DynamoDB for prediction caching
- S3 for historical price data

**Key Functions**:
- `getPricePrediction(cropType, location, days)`: Returns price forecast
- `getHistoricalPrices(cropType, location, startDate, endDate)`: Returns historical data
- `cachePrediction(cropType, location, predictions)`: Caches predictions for performance
- `invalidateCache(cropType, location)`: Clears cached predictions

**API Endpoints**:
- `GET /api/v1/predictions/price` - Get price predictions
  - Query params: cropType, location, days (default 30)
- `GET /api/v1/predictions/price/history` - Get historical prices
  - Query params: cropType, location, startDate, endDate

**Caching Strategy**:
- Cache predictions for 24 hours
- Cache key: `price:{cropType}:{location}:{date}`
- Automatic cache invalidation on model updates
- Cache hit rate target: >80%

**Model Integration**:
- SageMaker real-time endpoint
- Batch prediction for common crop-location pairs
- Fallback to cached predictions if endpoint unavailable
