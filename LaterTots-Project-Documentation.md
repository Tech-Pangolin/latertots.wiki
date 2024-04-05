
# Method

#### Architecture Overview

The application will be built using a modern web development stack, focusing on simplicity, scalability, and ease of development:

1. **Frontend:** The frontend will be developed using React, leveraging its component-based architecture to build a responsive user interface. For the UI design framework, we'll choose between Bootstrap and Material-UI based on your preference for styling and component availability.
2. **Backend and Database:** Firebase will serve as both the backend and database. It provides a comprehensive suite of features including a real-time NoSQL database, cloud functions for backend logic, and hosting capabilities. This choice simplifies the architecture by eliminating the need to manage separate backend and database layers.
3. **User Authentication:** Firebase Authentication will handle user authentication, supporting various methods and simplifying user management.

#### Key Components

1. **User Authentication:** Utilize Firebase Authentication to manage user sign-up, sign-in, and session management.
2. **Profile Management:** Store and retrieve user and children's profiles in Firebase's Firestore database, structuring documents to effectively represent parent-child relationships and related data.
3. **Scheduling Engine:** Implement a scheduling feature using Firestore to store and manage booking data, ensuring conflict-free scheduling and real-time updates.
4. **Notification System:** Integrate Firebase Cloud Messaging for email notifications, with the potential to expand to SMS notifications if required.
5. **Admin Dashboard:** Develop an admin dashboard within the React application, utilizing Firebase for real-time data retrieval and management, enabling admins to set default availability, block off hours, and manage user data.

#### Preliminary Component Diagram (Conceptual)

The component diagram will illustrate how the React frontend interacts with Firebase services, demonstrating the flow for authentication, data retrieval, and updates.

# Database Schema Design

1. **Users Collection:** This collection will store user profiles, including parents and admin.
   - Fields: UserID, Name, Email, CellNumber, Address, Role (Parent/Admin), Photo (optional), EmergencyContact (Name, CellNumber, Relation).
   - Sub-collection for children: ChildID, Name, DOB, Allergies (array of strings), Notes (text), Photo, EmergencyContact (Name, CellNumber, Relation), AllowableGuardian (Name, CellNumber, Relation), Medications (array of objects with details), DoctorContact (Name, CellNumber).
   
   - #### Implementation Considerations:
	- **Profile Management:** Ensure the UI provides intuitive forms for parents to add detailed information for themselves and their children. Implement validations and checks for data integrity and completeness.
	- **Data Access:** Implement secure and efficient queries to retrieve and update user and child profiles, ensuring data privacy and quick access.
	- **Photo Storage:** Consider using Firebase Storage to store photographs, linking them to user and child profiles via URLs stored in Firestore.

2. **Scheduling Collection:** To manage booking details.
   - Fields: BookingID, ParentUserID, ChildID(s), DateTime, Duration, Status, and potentially PaymentStatus.

3. **Availability Collection:** Specifically for admin to manage their availability.
   - Fields: Date, TimeBlocks (array of available hours or blocked hours).

4. **Notifications Collection:** To manage and log notifications sent.
   - Fields: NotificationID, UserID, Type (Email/SMS), Content, Status, and Timestamp.

# Component Design

We'll outline some key React components:

1. **Authentication Components:** SignIn, SignUp, and UserContext for managing auth state.
2. **Profile Components:** UserProfile for viewing and editing user and child profiles, AdminProfile for admin-specific functionalities.
3. **Scheduling Components:** Scheduler for booking slots, BookingHistory to view past bookings, AvailabilityManager for admins.
4. **Notification Component:** To display and manage notifications for the user.

# Scheduling Logic

- Implement functions to check for available slots based on admin availability and existing bookings.
- Logic to handle booking requests, including validation checks (e.g., no more than 5 children per slot).
- Functions to update both user and admin calendars upon successful booking.

# Notification Integration

- Set up triggers in Firestore for booking confirmations, cancellations, and reminders.
- Use Firebase Cloud Messaging to send out these notifications, with templates for different types of messages.

# Preliminary Implementation Plan

1. **Setup Firebase Project:** Initialize Firestore, Authentication, and Cloud Messaging.
2. **Develop and Test Authentication Flow:** Ensure robust auth processes.
3. **Database Setup:** Implement the schema in Firestore, develop and test CRUD operations.
4. **Build Frontend Components:** Develop the React components, integrating with Firebase.
5. **Implement Scheduling Logic:** Code the backend logic for scheduling and availability management.
6. **Integrate Notifications:** Develop the notification system using Firebase Cloud Messaging.
