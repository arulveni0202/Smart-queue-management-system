# SYSTEM ARCHITECTURE

## Smart Queue Management System

### 1. Patient Interface
- Patient registration and login.
- Department and doctor selection.
- Appointment booking.
- Digital token display.

### 2. Application Server
- Processes patient requests.
- Handles appointment details.
- Connects frontend and database.

### 3. Queue Management Module
- Maintains patient queue.
- Updates token status.
- Handles emergency priority.

### 4. Database
- Stores patient information.
- Stores appointment details.
- Maintains queue information.
- Stores doctor availability.

### 5. AI-Assisted Prediction
- Analyses queue information.
- Estimates waiting time.
- Considers doctor availability.

### 6. Doctor Dashboard
- Displays waiting patients.
- Shows current token.
- Updates consultation status.

### 7. Admin Dashboard
- Monitors patient flow.
- Checks doctor availability.
- Manages hospital operations.

## Architecture Flow

Patient Interface
        ↓
Application Server
        ↓
Queue Management Module
        ↓
Database
        ↓
AI-Assisted Waiting-Time Prediction
        ↓
Doctor Dashboard / Admin Dashboard
