# Requirements Document

## Introduction

This document specifies the requirements for adding a contact form feature to the existing quiz application. The contact form will allow users to submit their contact information and messages through a new dedicated page that integrates with the existing Node.js/Express backend and vanilla JavaScript frontend.

## Glossary

- **Contact_Form_Page**: The new HTML page containing the contact form interface
- **Contact_API**: The backend API endpoint that receives and processes contact form submissions
- **Frontend**: The vanilla JavaScript client-side application located in the fornt folder
- **Backend**: The Node.js/Express server application located in the quiz-api folder
- **Contact_Data**: An object containing name, email, and message fields submitted by users
- **Quiz_Page**: The existing main quiz application page (index.html)

## Requirements

### Requirement 1: Contact Form Page Creation

**User Story:** As a user, I want to access a contact form page from the main quiz page, so that I can send messages or inquiries to the application administrators.

#### Acceptance Criteria

1. THE Frontend SHALL provide a contact form page accessible via a navigation link from the Quiz_Page
2. THE Contact_Form_Page SHALL follow the existing project styling defined in estilos.css
3. THE Contact_Form_Page SHALL display input fields for name, email, and message
4. THE Contact_Form_Page SHALL provide a navigation link back to the Quiz_Page

### Requirement 2: Contact Data Collection

**User Story:** As a user, I want to enter my contact information in a form, so that I can communicate with the application administrators.

#### Acceptance Criteria

1. WHEN a user enters data in the name field, THE Contact_Form_Page SHALL accept text input of at least 2 characters
2. WHEN a user enters data in the email field, THE Contact_Form_Page SHALL accept text input in valid email format
3. WHEN a user enters data in the message field, THE Contact_Form_Page SHALL accept text input of at least 10 characters
4. WHEN a user attempts to submit with empty required fields, THE Contact_Form_Page SHALL prevent submission and display validation messages
5. WHEN a user attempts to submit with invalid email format, THE Contact_Form_Page SHALL prevent submission and display an error message

### Requirement 3: Contact Data Submission

**User Story:** As a user, I want to submit my contact information, so that my message is sent to the application administrators.

#### Acceptance Criteria

1. WHEN a user clicks the submit button with valid data, THE Frontend SHALL send a POST request to the Contact_API endpoint
2. WHEN sending the request, THE Frontend SHALL include Contact_Data in JSON format in the request body
3. WHEN the submission is in progress, THE Contact_Form_Page SHALL display a loading indicator to prevent duplicate submissions
4. THE Frontend SHALL use the fetch API consistent with the existing quiz functionality

### Requirement 4: Backend API Endpoint

**User Story:** As a system, I want to receive contact form submissions through an API endpoint, so that contact data can be processed and stored.

#### Acceptance Criteria

1. THE Backend SHALL provide a POST endpoint at /api/contact for receiving contact submissions
2. WHEN the Contact_API receives a POST request, THE Backend SHALL validate that Contact_Data contains name, email, and message fields
3. WHEN the Contact_API receives valid Contact_Data, THE Backend SHALL respond with a success status code (200) and confirmation message
4. WHEN the Contact_API receives invalid or incomplete Contact_Data, THE Backend SHALL respond with an error status code (400) and descriptive error message
5. THE Backend SHALL follow the existing project structure with separate route and controller files

### Requirement 5: Submission Confirmation

**User Story:** As a user, I want to see confirmation when my message is sent successfully, so that I know my contact information was received.

#### Acceptance Criteria

1. WHEN the Contact_API responds with success, THE Contact_Form_Page SHALL display a success confirmation message
2. WHEN the Contact_API responds with success, THE Contact_Form_Page SHALL clear all form input fields
3. WHEN the Contact_API responds with an error, THE Contact_Form_Page SHALL display an error message with details
4. THE Contact_Form_Page SHALL style success messages with the existing "ok" CSS class
5. THE Contact_Form_Page SHALL style error messages with the existing "bad" CSS class

### Requirement 6: Project Structure Consistency

**User Story:** As a developer, I want the contact form feature to follow the existing project structure, so that the codebase remains maintainable and consistent.

#### Acceptance Criteria

1. THE Backend SHALL organize contact routes in a file following the pattern routes/contact.routes.js
2. THE Backend SHALL organize contact controller logic in a file following the pattern controllers/contact.controller.js
3. THE Backend SHALL register contact routes in app.js consistent with existing question routes
4. THE Frontend SHALL use the same API base URL pattern as the existing quiz functionality
5. THE Contact_Form_Page SHALL use the existing estilos.css stylesheet without modifications
