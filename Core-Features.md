# Core Features of the DSD Services Platform

## Table of Contents

1. [Client Appointment Scheduling, Dashboard, and Account](#1-client-appointment-scheduling-dashboard-and-account)
2. [Service Parts Management](#2-service-parts-management)
3. [Email Notifications](#3-email-notifications)
4. [Technician Dashboard](#4-technician-dashboard)
5. [Admin Dashboard](#5-admin-dashboard)
6. [User Account Management](#6-user-account-management)

## 1. Client Appointment Scheduling, Dashboard, and Account
**User perspective:**
- **Scheduling:** Clients can register, log in, and easily schedule appointments directly through the platform. Upon completing the scheduling process, they will receive an email notifying them that their appointment request has been received.
- **Dashboard:** Once logged in, clients can access a personalized dashboard where they can view upcoming appointments, click a button to easily schedule a new appointment, and review service history.
  
**Technical perspective:**  
- **Scheduling:** 
  - **Process:** Clients use a step form to progress through the scheduling process where they select the department and service type they need, view a calendar and click on available timeslots, enter their contact information or use an existing address, add any additional details about the job, and confirm before submitting. 
  - **Data Management:** The relational database stores and manages appointment data along with saving contact information to the user's profile if it was not previously added.
- **Dashboard:** 
  - **Role-Based Authentication:** Ensures that clients can only access their own data, such as scheduled appointments and service history. 
  - **Data Integration:** Data is pulled from the backend and displayed in a convenient layout, displaying only the information that clients need to view.

## 2. Service Parts Management

## 3. Email Notifications

## 4. Technician Dashboard

## 5. Admin Dashboard

## 6. User Account Management 
**User perspective:** Users can view and edit their account including their address and contact information. They can also easily change their password when needed.

**Technical perspective:**
- **Authentication & Security:** Role-based authentication and row-level security allow users to access and modify only their own data securely.
- **Real-Time Updates:** Any changes made to user information are updated in the backend and displayed in real time.
- **Password Reset:** Users can securely reset their password via an email link.