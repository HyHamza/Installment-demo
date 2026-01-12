# Prompt for Building a Loan and Installment Management Application

## 1. High-Level Overview

You are tasked with building a web application for managing loans and installments. The application should be designed for small businesses or individuals who need to track loans, payments, and customers. It should be a multi-user application where each user (or "profile") can manage their own set of customers, projects, and investments.

The application should be a full-stack application, with a responsive frontend built with a modern JavaScript framework (like React or Vue.js) and a robust backend that can handle data storage, user authentication, and business logic.

## 2. Key Features

### 2.1. Dashboard
- A central dashboard that provides an at-a-glance overview of key financial metrics.
- Display "Total Collected," "Pending Amount," and "Expected Total" amounts.
- A chart showing collection trends over the last 7 days.
- Quick action buttons for common tasks like "View Customers" and "Daily Tick."

### 2.2. Customer Management
- Ability to add, edit, and view customer information.
- Each customer should have a name, phone number, photo, and a document associated with them.
- A "Status" field to indicate if a customer is active or inactive.

### 2.3. Project Management
- Customers can have multiple projects, each representing a separate loan or service.
- Each project has a name, description, total amount, installment amount, start date, and end date.
- The ability to track the status of each project (active or inactive).

### 2.4. Installment Tracking
- Record installment payments for each customer/project.
- Each installment has an amount, date, payment method, and notes.
- The system should automatically calculate the remaining balance for each project.

### 2.5. Investment Tracking
- A separate section for tracking investments made by the user/profile.
- Each investment has an amount, type (e.g., capital, loan, profit reinvestment), description, and date.
- This feature is intended for an admin or the primary user to track the capital flow into the business.

### 2.6. User Profiles
- The application should support multiple user profiles.
- Each profile has its own set of customers, projects, and investments, ensuring data isolation between users.

### 2.7. Offline Support (Optional but Recommended)
- The application should have some level of offline support, allowing users to view and even record data when they don't have an internet connection.
- A synchronization mechanism to sync local changes with the server when the connection is restored.

## 3. User Stories

### 3.1. As a business owner, I want to:
- See a summary of my business's financial health on the dashboard so that I can make informed decisions.
- Add new customers and their loan details so that I can start tracking their payments.
- Record new installment payments from customers so that my records are always up-to-date.
- View a list of all my customers and their outstanding balances so that I can follow up with them.
- Create multiple projects for a single customer to manage different loans or services separately.
- Track my investments in the business to understand my capital allocation.

### 3.2. As a user, I want to:
- Be able to log in to my profile securely.
- Have a responsive and easy-to-use interface that works on both desktop and mobile devices.
- Be able to use the app even with a slow or intermittent internet connection.

## 4. Data Model

The database should consist of the following tables:

- **`profiles`**: Stores user profiles.
  - `id` (Primary Key)
  - `name`
  - `created_at`

- **`customers`**: Stores customer information.
  - `id` (Primary Key)
  - `profile_id` (Foreign Key to `profiles`)
  - `name`
  - `phone`
  - `total_amount` (This might be a calculated field based on projects)
  - `installment_amount` (This might also be project-specific)
  - `photo_url`
  - `document_url`
  - `is_active`
  - `created_at`

- **`projects`**: Stores project/loan details for each customer.
  - `id` (Primary Key)
  - `customer_id` (Foreign Key to `customers`)
  - `profile_id` (Foreign Key to `profiles`)
  - `name`
  - `description`
  - `total_amount`
  - `installment_amount`
  - `start_date`
  - `end_date`
  - `is_active`
  - `created_at`

- **`installments`**: Stores installment payment records.
  - `id` (Primary Key)
  - `customer_id` (Foreign Key to `customers`)
  - `project_id` (Foreign Key to `projects`)
  - `amount`
  - `date`
  - `payment_method`
  - `notes`
  - `created_at`

- **`investments`**: Stores investment records for each profile.
  - `id` (Primary Key)
  - `profile_id` (Foreign Key to `profiles`)
  - `amount`
  - `investment_type`
  - `description`
  - `date`
  - `created_at`

## 5. Non-Functional Requirements

- **Performance:** The application should be fast and responsive, even with a large amount of data.
- **Security:** User data should be secure, and proper authentication and authorization mechanisms should be in place.
- **Usability:** The user interface should be intuitive and easy to use.
- **Scalability:** The application should be designed to handle a growing number of users and data.
