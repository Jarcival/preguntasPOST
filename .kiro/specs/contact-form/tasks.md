# Implementation Plan: Contact Form Feature

## Overview

This implementation plan breaks down the contact form feature into discrete coding tasks. The implementation follows the existing project structure with Express.js backend (quiz-api folder) and vanilla JavaScript frontend (fornt folder). Each task builds incrementally, ensuring the feature integrates seamlessly with the existing quiz application.

## Tasks

- [ ] 1. Set up backend contact API structure
  - Create routes/contact.routes.js file with POST endpoint definition
  - Create controllers/contact.controller.js file with submitContact function stub
  - Register contact routes in app.js using app.use("/api/contact", contactRoutes)
  - _Requirements: 4.1, 6.1, 6.2, 6.3_

- [ ] 2. Implement backend validation and response logic
  - [ ] 2.1 Implement contact data validation in submitContact controller
    - Validate all required fields (name, email, message) are present
    - Validate name length (>= 2 characters after trim)
    - Validate message length (>= 10 characters after trim)
    - Validate email format using regex pattern /^[^\s@]+@[^\s@]+\.[^\s@]+$/
    - Return 400 status with descriptive error messages for validation failures
    - _Requirements: 4.2, 4.4_
  
  - [ ]* 2.2 Write property test for backend validation
    - **Property 6: Backend validates and responds appropriately**
    - **Validates: Requirements 4.2, 4.3, 4.4**
  
  - [ ] 2.3 Implement success response in submitContact controller
    - Log contact submission to console
    - Return 200 status with success message in JSON format
    - _Requirements: 4.3_
  
  - [ ]* 2.4 Write unit tests for backend controller
    - Test missing fields return 400
    - Test invalid name/message length returns 400
    - Test invalid email format returns 400
    - Test valid data returns 200 with success message
    - _Requirements: 4.2, 4.3, 4.4_

- [ ] 3. Checkpoint - Test backend API
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 4. Create contact form HTML page
  - [ ] 4.1 Create fornt/contact.html with form structure
    - Add HTML boilerplate with Spanish language and charset
    - Link to existing estilos.css stylesheet
    - Add page title "Contacto - Cuestionario"
    - Add navigation link back to index.html
    - Create form with id="contactForm" containing name, email, and message inputs
    - Add submit button
    - Add div with id="resultado" for displaying messages
    - Link to contact.js script file
    - _Requirements: 1.1, 1.3, 1.4, 6.5_
  
  - [ ]* 4.2 Write unit tests for HTML structure
    - Test that form contains name, email, and message input fields
    - Test that submit button exists
    - Test that navigation link to index.html exists
    - _Requirements: 1.3, 1.4_

- [ ] 5. Implement frontend form validation and submission
  - [ ] 5.1 Create fornt/contact.js with API configuration
    - Define API constant with base URL (https://backprueba-qqqd.onrender.com/api/contact)
    - Get references to form, input fields, and resultado div
    - _Requirements: 6.4_
  
  - [ ] 5.2 Implement client-side validation function
    - Create validateForm function that checks name length (>= 2 chars)
    - Validate email format using regex
    - Validate message length (>= 10 chars)
    - Return validation result with error messages
    - _Requirements: 2.1, 2.2, 2.3_
  
  - [ ]* 5.3 Write property test for form validation
    - **Property 1: Form validation accepts valid inputs**
    - **Property 3: Form validation rejects invalid inputs**
    - **Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**
  
  - [ ] 5.4 Implement form submission handler
    - Add event listener for form submit event
    - Prevent default form submission
    - Call validateForm and display errors if validation fails
    - Show loading state (disable form, display loading message)
    - Send POST request to API using fetch with JSON body
    - Handle response (success or error)
    - _Requirements: 2.4, 2.5, 3.1, 3.2, 3.3_
  
  - [ ]* 5.5 Write property test for request formatting
    - **Property 4: Frontend sends properly formatted requests**
    - **Validates: Requirements 3.1, 3.2**

- [ ] 6. Implement response handling and user feedback
  - [ ] 6.1 Implement success response handler
    - Display success message in resultado div
    - Apply "ok" CSS class to success message
    - Clear all form input fields
    - Re-enable form
    - _Requirements: 5.1, 5.2, 5.4_
  
  - [ ] 6.2 Implement error response handler
    - Parse error message from API response
    - Display error message in resultado div
    - Apply "bad" CSS class to error message
    - Re-enable form (keep form data)
    - _Requirements: 5.3, 5.5_
  
  - [ ] 6.3 Implement network error handler
    - Catch fetch errors (network failures)
    - Display user-friendly error message
    - Apply "bad" CSS class
    - Re-enable form
    - _Requirements: 5.3, 5.5_
  
  - [ ]* 6.4 Write property tests for response handling
    - **Property 7: Successful submission handling**
    - **Property 8: Error response display**
    - **Property 9: Message styling correctness**
    - **Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**
  
  - [ ]* 6.5 Write unit tests for UI state management
    - Test loading indicator appears during submission
    - Test form is disabled during submission
    - Test form fields are cleared on success
    - Test error messages display correctly
    - _Requirements: 3.3, 5.1, 5.2, 5.3_

- [ ] 7. Add navigation link to quiz page
  - [ ] 7.1 Add contact link to fornt/index.html
    - Add anchor tag linking to contact.html
    - Place link in appropriate location (after h1 tags)
    - Use consistent styling with existing page
    - _Requirements: 1.1_

- [ ] 8. Final checkpoint - Integration testing
  - Ensure all tests pass, ask the user if questions arise.
  - Manually test navigation between pages
  - Manually test form submission with valid data
  - Manually test form validation with invalid data
  - Verify error messages display correctly
  - Verify success confirmation works as expected

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- The implementation follows the existing project structure (routes/controllers pattern)
- Frontend uses vanilla JavaScript and fetch API consistent with existing quiz functionality
- Backend follows Express.js patterns established in the quiz API
- All styling uses the existing estilos.css without modifications
- Property tests should use fast-check library with minimum 100 iterations
- Each property test must include a comment tag: `// Feature: contact-form, Property {number}: {property_text}`
