# Core Features of the DSD Services Platform

### Table of Contents

1. [Client Appointment Scheduling and Dashboard](#1-client-appointment-scheduling-dashboard)
2. [Service Parts Management](#2-service-parts-management)
3. [Email Notifications](#3-email-notifications)
4. [Technician Dashboard](#4-technician-dashboard)
5. [Admin Dashboard](#5-admin-dashboard)
6. [User Account Management](#6-user-account-management)

***

## 1. Client Appointment Scheduling and Dashboard
**User perspective:**
- **Scheduling:** Clients can register, log in, and easily schedule appointments directly through the platform. If clients miss a required field, they will receive an error notification to help them complete the form. Upon completing the scheduling process, they will receive a confirmation.
- **Dashboard:** Once logged in, clients can access a personalized dashboard where they can view upcoming appointments, click a button to easily schedule a new appointment, and review service history.
  
**Technical perspective:**  
- **Scheduling:** 
  - **Process:** Clients use a step form to progress through the scheduling process where they select the department and service type they need, view a calendar and click on available timeslots, use an existing address (if on file), or enter a new address, add any additional details about the job, and confirm before submitting. If a required field is left empty, the system triggers an error message to notify the client and prevents form submission until the missing information is provided.
  - **Data Management:** The relational database stores and manages appointment data along with saving contact information to the user's profile if it was not previously added.
- **Dashboard:** 
  - **Role-Based Authentication:** Ensures that clients can only access their own data, such as scheduled appointments and service history. 
  - **Data Integration:** Data is pulled from the backend and displayed in a convenient layout, displaying only the information that clients need to view.

***

## 2. Service Parts Management
**User perspective:**
- **Technician:** Technicians receive notifications about parts needed for work orders, which they can view on their dashboards.  Technicians can view work order cards on their dashboards, with an icon indicator showing when a work order has missing parts. When a work order is expanded, technicians can see a list of all parts required for the service, along with how many parts have been reserved from inventory.
- **Admin:** Admins can add new service types and link specific parts and quantities to each service type. Additionally, **admins are notified via email** when there are missing parts for a work order, triggering an alert to restock those parts.

**Technical perspective:**
- Work order data is stored in a **relational database**, which tracks parts assigned to each work order. This data is displayed on both technician and admin dashboards with real-time updates.
- When a particular service is selected, the parts and quantities needed for that service are predetermined. When the work order is booked, the parts inventory is checked for those parts and quantities. The parts and quantities available are added to the **"Reserved Parts"** table along with the work order id for later reference. If some of the quantities of those reserved parts are 0 or are less than the needed quantities, then they will get added to the **"Missing Parts"** table that alerts technicians and admins about the missing inventory associated with that specific order.
- **Role-based authentication** ensures that only authorized users (technicians or admins) can access relevant parts data, while only admins can access and modify the inventory.
- **Email notifications** are triggered by the backend when work orders are placed and inventory levels for specific parts need to be restocked. These notifications help ensure that technicians and admins stay informed about any missing parts and can take action accordingly.

***

## 3. Email Notifications
**User perspective:**
- **Client:** Clients receive email confirmations when they successfully schedule an appointment.
- **Technician:** Technicians receive email notifications after a work order is placed, detailing the service type and parts needed, as well as any missing parts that must be picked up prior to the job.
- **Admin:** Admins receive email alerts when parts need to be restocked in the inventory.

**Technical perspective:** Email notifications are triggered by the backend whenever certain actions take place—such as a work order being placed, an appointment being scheduled, or parts needing to be restocked. These notifications ensure that all parties stay informed and can take any necessary further steps.

***

## 4. Technician Dashboard
**User perspective:** 
- The dashboard provides a personalized overview of upcoming and today's work orders, filtered by the date.
- Technicians can view detailed work order information, including the service type, required parts, and the parts reserved for their appointment. The work orders also display client information, such as their name, contact details, and any job-specific notes provided by the client. Technicians can edit the "Appointment notes" section to add updates or comments, which will be visible to the client.

**Technical perspective:**
- Work order data is filtered and displayed based on the technician's assigned tasks. Role-based authentication ensures that technicians only have access to their own work orders and job details.
- The "Additional Notes" section allows technicians to provide feedback or instructions for the client. These notes are updated in real time and made visible to the client through the platform.
- The dashboard integrates with a calendar that pulls appointment data from the backend, displaying the technician's schedule, including appointments, breaks, and working hours. Technicians can interact with individual appointments to access more detailed job information.

***

## 5. Admin Dashboard
**User perspective:** Admins can view, create, update and delete:
- **Departments:** Further branches to the business can be added or modified here (e.g. 'Roofing').
- **Service Types:** Managing service types includes the addition of the parts and quantities needed for that particular service. 
- **Parts Inventory:** Admins can track and modify part quantities and add restocked items as well as add or remove specific parts from the inventory.
- **Technicians:** Admins can manage technician profiles and add their scheduled work days and hours.
- **Work Orders:** Admins can edit appointment notes and manage work orders in addition to viewing each technician's upcoming work orders.
- **Clients:** Any necessary changes to client info can be made here by an admin.


**Technical perspective:**
- The admin dashboard is built with full CRUD (Create, Read, Update, Delete) functionality, allowing admins to interact with and manage the system’s key data entities (Departments, Service Types, Technicians, Clients, Parts Inventory, and Work Orders).
- Admins can filter work orders by technician, and can search for specific parts in the inventory.
- Role-based authentication ensures that only users with admin privileges can access these management functions.
- The data for departments, service types, technicians, clients, parts inventory, and work orders are stored in a relational database, with real-time synchronization and updates reflected across the platform.

***

## 6. User Account Management 
**User perspective:** Users can view and edit their account including their address and contact information. They can also easily change their password when needed.

**Technical perspective:**
- **Authentication & Security:** Role-based authentication and row-level security allow users to access and modify only their own data securely.
- **Real-Time Updates:** Any changes made to user information are updated in the backend and displayed in real time.
- **Password Reset:** Users can securely reset their password via an email link.