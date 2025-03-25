# Core Features of the DSD Services Platform

### Table of Contents

1. [Client Appointment Scheduling, Dashboard, and Account](#1-client-appointment-scheduling-dashboard-and-account)
2. [Service Parts Management](#2-service-parts-management)
3. [Email Notifications](#3-email-notifications)
4. [Technician Dashboard](#4-technician-dashboard)
5. [Admin Dashboard](#5-admin-dashboard)
6. [User Account Management](#6-user-account-management)

## 1. Client Appointment Scheduling, Dashboard, and Account
**User perspective:**
- **Scheduling:** Clients can register, log in, and easily schedule appointments directly through the platform. If clients miss a required field, they will receive an error notification to help them complete the form. Upon completing the scheduling process, they will receive an email confirming their appointment.
- **Dashboard:** Once logged in, clients can access a personalized dashboard where they can view upcoming appointments, click a button to easily schedule a new appointment, and review service history.
  
**Technical perspective:**  
- **Scheduling:** 
  - **Process:** Clients use a step form to progress through the scheduling process where they select the department and service type they need, view a calendar and click on available timeslots, use an existing address (if on file), or enter a new address, add any additional details about the job, and confirm before submitting. If a required field is left empty, the system triggers an error message to notify the client and prevents form submission until the missing information is provided. Upon successful form submission, the system sends an email confirmation to the client.
  - **Data Management:** The relational database stores and manages appointment data along with saving contact information to the user's profile if it was not previously added.
- **Dashboard:** 
  - **Role-Based Authentication:** Ensures that clients can only access their own data, such as scheduled appointments and service history. 
  - **Data Integration:** Data is pulled from the backend and displayed in a convenient layout, displaying only the information that clients need to view.

## 2. Service Parts Management
**User perspective:**
- **Technician:** Technicians receive an email notification after a work order is placed, which includes details about the service type, parts needed, and any parts that are missing and need to be picked up before the job. Technicians can view work order cards on their dashboards, with an icon indicator showing when a work order has missing parts. When a work order is expanded, technicians can see a list of all parts required for the service, along with how many parts have been reserved from inventory.
- **Admin:** Admins can add new service types and link specific parts and quantities to each service type. Additionally, admins are notified via email when there are missing parts for a work order, triggering an alert to restock those parts.

**Technical perspective:**
- Work order data is stored in a relational database, which tracks parts assigned to each work order. This data is displayed on both technician and admin dashboards with real-time updates.
- Role-based authentication ensures that only authorized users (technicians or admins) can access the relevant parts data for each work order.
- Email notifications are triggered by the backend when work orders are placed and inventory levels for specific parts need to be restocked. These notifications help ensure that technicians and admins stay informed about any missing parts and can take action accordingly.

## 3. Email Notifications
**User perspective:**
- **Client:**
- **Technician:**
- **Admin:**

**Technical perspective:**

## 4. Technician Dashboard
**User perspective:**

**Technical perspective:**

## 5. Admin Dashboard
**User perspective:**

**Technical perspective:**

## 6. User Account Management 
**User perspective:** Users can view and edit their account including their address and contact information. They can also easily change their password when needed.

**Technical perspective:**
- **Authentication & Security:** Role-based authentication and row-level security allow users to access and modify only their own data securely.
- **Real-Time Updates:** Any changes made to user information are updated in the backend and displayed in real time.
- **Password Reset:** Users can securely reset their password via an email link.