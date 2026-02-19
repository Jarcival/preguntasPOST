# Design Document: Contact Form Feature

## Overview

The contact form feature adds a new page to the quiz application that allows users to submit contact information (name, email, message) to the backend. The implementation follows the existing architecture pattern with Express.js routes and controllers on the backend, and vanilla JavaScript with fetch API on the frontend.

The feature integrates seamlessly with the existing codebase by:
- Following the established routes/controllers pattern in the backend
- Using the same styling (estilos.css) and design patterns as the quiz page
- Maintaining consistency with the existing API communication approach
- Requiring minimal changes to the existing codebase (only adding a navigation link)

## Architecture

The contact form follows a client-server architecture consistent with the existing quiz functionality:

```
Frontend (fornt/)                    Backend (quiz-api/)
┌─────────────────┐                 ┌──────────────────┐
│  index.html     │◄────link────────┤                  │
│  (Quiz Page)    │                 │                  │
└─────────────────┘                 │                  │
        │                           │                  │
     [link]                         │                  │
        │                           │                  │
        ▼                           │                  │
┌─────────────────┐                 │                  │
│  contact.html   │                 │                  │
│  (Contact Page) │                 │                  │
└─────────────────┘                 │                  │
        │                           │                  │
        │ POST /api/contact         │                  │
        └──────────────────────────►│  app.js          │
                                    │    │             │
                                    │    ▼             │
                                    │  routes/         │
                                    │  contact.routes  │
                                    │    │             │
                                    │    ▼             │
                                    │  controllers/    │
                                    │  contact.ctrl    │
                                    └──────────────────┘
```

### Communication Flow

1. User navigates from index.html to contact.html via navigation link
2. User fills out the contact form with name, email, and message
3. Frontend validates input before submission
4. Frontend sends POST request to /api/contact with JSON payload
5. Backend validates the request data
6. Backend responds with success or error status
7. Frontend displays appropriate confirmation or error message

## Components and Interfaces

### Frontend Components

#### 1. Contact Form Page (contact.html)

**Purpose**: Provides the user interface for submitting contact information

**Structure**:
```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <title>Contacto - Cuestionario</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Formulario de Contacto</h1>
  
  <a href="index.html">← Volver al Cuestionario</a>
  
  <form id="contactForm">
    <div class="card">
      <label>Nombre:</label>
      <input type="text" id="name" name="name" required minlength="2">
      
      <label>Email:</label>
      <input type="email" id="email" name="email" required>
      
      <label>Mensaje:</label>
      <textarea id="message" name="message" required minlength="10" rows="5"></textarea>
      
      <button type="submit">Enviar</button>
    </div>
  </form>
  
  <div id="resultado"></div>
  
  <script src="contact.js"></script>
</body>
</html>
```

**Key Elements**:
- Navigation link back to index.html
- Form with three input fields (name, email, message)
- Submit button
- Result div for displaying confirmation/error messages
- External JavaScript file for behavior

#### 2. Contact Form Script (contact.js)

**Purpose**: Handles form validation, API communication, and user feedback

**Key Functions**:

```javascript
// API endpoint configuration
const API = "https://backprueba-qqqd.onrender.com/api/contact";

// Form submission handler
async function handleSubmit(event) {
  // 1. Prevent default form submission
  // 2. Validate form inputs
  // 3. Show loading state
  // 4. Send POST request with fetch API
  // 5. Handle response (success or error)
  // 6. Display result message
  // 7. Clear form on success
}

// Client-side validation
function validateForm(name, email, message) {
  // Validate name length (>= 2 characters)
  // Validate email format
  // Validate message length (>= 10 characters)
  // Return validation result
}

// Display result message
function displayResult(message, isSuccess) {
  // Show message in resultado div
  // Apply "ok" or "bad" CSS class
}
```

**Validation Rules**:
- Name: minimum 2 characters, required
- Email: valid email format, required
- Message: minimum 10 characters, required

#### 3. Navigation Link Addition (index.html)

**Modification**: Add a link to contact.html in the existing quiz page

```html
<!-- Add after the h1 tags in index.html -->
<a href="contact.html">Contacto</a>
```

### Backend Components

#### 1. Contact Routes (routes/contact.routes.js)

**Purpose**: Define the API endpoint for contact form submissions

```javascript
const express = require("express");
const router = express.Router();
const { submitContact } = require("../controllers/contact.controller");

// POST endpoint for contact form submission
router.post("/", submitContact);

module.exports = router;
```

**Endpoint**:
- `POST /api/contact` - Receives and processes contact form submissions

#### 2. Contact Controller (controllers/contact.controller.js)

**Purpose**: Handle business logic for contact form submissions

```javascript
const submitContact = (req, res) => {
  // 1. Extract contact data from request body
  const { name, email, message } = req.body;
  
  // 2. Validate required fields
  if (!name || !email || !message) {
    return res.status(400).json({
      success: false,
      message: "Todos los campos son requeridos"
    });
  }
  
  // 3. Validate field lengths
  if (name.trim().length < 2) {
    return res.status(400).json({
      success: false,
      message: "El nombre debe tener al menos 2 caracteres"
    });
  }
  
  if (message.trim().length < 10) {
    return res.status(400).json({
      success: false,
      message: "El mensaje debe tener al menos 10 caracteres"
    });
  }
  
  // 4. Validate email format
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  if (!emailRegex.test(email)) {
    return res.status(400).json({
      success: false,
      message: "El formato del email no es válido"
    });
  }
  
  // 5. Log the contact submission (for now, just logging)
  console.log("Contacto recibido:", { name, email, message });
  
  // 6. Return success response
  return res.status(200).json({
    success: true,
    message: "Mensaje enviado correctamente. ¡Gracias por contactarnos!"
  });
};

module.exports = { submitContact };
```

**Validation Logic**:
- Check all required fields are present
- Validate name length (>= 2 characters after trim)
- Validate message length (>= 10 characters after trim)
- Validate email format using regex pattern
- Return appropriate error messages for validation failures

**Response Format**:
```javascript
// Success response
{
  success: true,
  message: "Mensaje enviado correctamente. ¡Gracias por contactarnos!"
}

// Error response
{
  success: false,
  message: "Descriptive error message"
}
```

#### 3. App Configuration Update (app.js)

**Modification**: Register the contact routes in the main application file

```javascript
// Add after the questions routes registration
const contactRoutes = require("./routes/contact.routes");
app.use("/api/contact", contactRoutes);
```

## Data Models

### Contact Submission Data

**Structure**:
```javascript
{
  name: String,     // User's name (min 2 characters)
  email: String,    // User's email (valid email format)
  message: String   // User's message (min 10 characters)
}
```

**Constraints**:
- `name`: Required, string, minimum 2 characters (trimmed)
- `email`: Required, string, must match email regex pattern
- `message`: Required, string, minimum 10 characters (trimmed)

**Example**:
```javascript
{
  name: "Jean Paulo Puentes",
  email: "jean@example.com",
  message: "Me gustaría obtener más información sobre el cuestionario."
}
```

### API Response Data

**Success Response**:
```javascript
{
  success: true,
  message: String   // Confirmation message
}
```

**Error Response**:
```javascript
{
  success: false,
  message: String   // Error description
}
```

## Correctness Properties


A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Form validation accepts valid inputs

*For any* contact form input where name has at least 2 characters, email matches valid email format, and message has at least 10 characters, the form validation should accept the input and allow submission.

**Validates: Requirements 2.1, 2.3**

### Property 2: Email validation correctness

*For any* string that matches the email regex pattern `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`, the email validation should accept it as valid.

**Validates: Requirements 2.2**

### Property 3: Form validation rejects invalid inputs

*For any* contact form input with empty required fields or invalid email format, the form validation should prevent submission and display appropriate error messages.

**Validates: Requirements 2.4, 2.5**

### Property 4: Frontend sends properly formatted requests

*For any* valid contact data (name, email, message), when the form is submitted, the frontend should send a POST request to /api/contact with the data in JSON format in the request body.

**Validates: Requirements 3.1, 3.2**

### Property 5: Loading state prevents duplicate submissions

*For any* form submission in progress, the contact form should display a loading indicator and prevent additional submissions until the current request completes.

**Validates: Requirements 3.3**

### Property 6: Backend validates and responds appropriately

*For any* POST request to /api/contact, if the request contains valid contact data (all required fields present, name >= 2 chars, message >= 10 chars, valid email), the backend should respond with status 200 and success message; otherwise it should respond with status 400 and a descriptive error message.

**Validates: Requirements 4.2, 4.3, 4.4**

### Property 7: Successful submission handling

*For any* successful API response (status 200), the contact form page should display a success confirmation message and clear all form input fields.

**Validates: Requirements 5.1, 5.2**

### Property 8: Error response display

*For any* error API response (status 400 or other error), the contact form page should display an error message containing the details from the response.

**Validates: Requirements 5.3**

### Property 9: Message styling correctness

*For any* success message displayed, the CSS class "ok" should be applied; for any error message displayed, the CSS class "bad" should be applied.

**Validates: Requirements 5.4, 5.5**

## Error Handling

### Frontend Error Handling

**Validation Errors**:
- Display inline validation messages for each field
- Prevent form submission when validation fails
- Use the "bad" CSS class for error message styling
- Clear error messages when user corrects the input

**Network Errors**:
- Catch fetch API errors (network failures, timeouts)
- Display user-friendly error message: "Error de conexión. Por favor, intenta nuevamente."
- Re-enable the form for retry
- Log errors to console for debugging

**API Error Responses**:
- Parse error messages from backend responses
- Display the specific error message from the API
- Maintain form data so user doesn't lose their input
- Style error messages with "bad" CSS class

### Backend Error Handling

**Validation Errors**:
- Return 400 status code for invalid input
- Provide specific error messages in Spanish:
  - "Todos los campos son requeridos" (missing fields)
  - "El nombre debe tener al menos 2 caracteres" (name too short)
  - "El mensaje debe tener al menos 10 caracteres" (message too short)
  - "El formato del email no es válido" (invalid email)

**Server Errors**:
- Catch unexpected errors in try-catch blocks
- Return 500 status code for server errors
- Log errors to console with full details
- Return generic error message to client: "Error del servidor. Por favor, intenta más tarde."

**Request Format Errors**:
- Validate Content-Type is application/json
- Return 400 for malformed JSON
- Return descriptive error messages

## Testing Strategy

### Dual Testing Approach

The contact form feature will be tested using both unit tests and property-based tests to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Both testing approaches are complementary and necessary. Unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across a wide range of inputs.

### Property-Based Testing

**Library**: For JavaScript/Node.js, we will use **fast-check** as the property-based testing library.

**Configuration**:
- Each property test must run a minimum of 100 iterations
- Each test must be tagged with a comment referencing the design property
- Tag format: `// Feature: contact-form, Property {number}: {property_text}`

**Property Test Coverage**:

1. **Property 1 - Form validation accepts valid inputs**
   - Generate random valid contact data (name >= 2 chars, valid email, message >= 10 chars)
   - Verify validation passes for all generated inputs

2. **Property 2 - Email validation correctness**
   - Generate random strings matching email regex pattern
   - Verify all are accepted as valid emails

3. **Property 3 - Form validation rejects invalid inputs**
   - Generate random invalid contact data (empty fields, invalid emails, short names/messages)
   - Verify validation fails and shows appropriate errors

4. **Property 6 - Backend validates and responds appropriately**
   - Generate random valid and invalid contact data
   - Verify backend returns correct status codes and messages

5. **Property 9 - Message styling correctness**
   - Generate random success and error scenarios
   - Verify correct CSS classes are applied

### Unit Testing

**Frontend Unit Tests** (using Jest or similar):

1. **Form element existence**:
   - Test that contact.html contains name, email, and message input fields
   - Test that submit button exists
   - Test that navigation link to index.html exists

2. **Validation edge cases**:
   - Test name with exactly 2 characters (boundary)
   - Test message with exactly 10 characters (boundary)
   - Test various invalid email formats (missing @, missing domain, etc.)
   - Test whitespace-only inputs

3. **API communication**:
   - Mock fetch API calls
   - Test that POST request is sent to correct endpoint
   - Test that request includes correct headers (Content-Type: application/json)
   - Test that request body contains form data

4. **UI state management**:
   - Test loading indicator appears during submission
   - Test form is disabled during submission
   - Test form is re-enabled after response
   - Test form fields are cleared on success

5. **Error display**:
   - Test success message display with "ok" class
   - Test error message display with "bad" class
   - Test network error handling

**Backend Unit Tests** (using Jest or Mocha):

1. **Endpoint existence**:
   - Test that POST /api/contact endpoint exists
   - Test that endpoint responds to requests

2. **Validation logic**:
   - Test missing name field returns 400
   - Test missing email field returns 400
   - Test missing message field returns 400
   - Test name with 1 character returns 400
   - Test message with 9 characters returns 400
   - Test invalid email formats return 400

3. **Success responses**:
   - Test valid contact data returns 200
   - Test response includes success: true
   - Test response includes confirmation message

4. **Error responses**:
   - Test invalid data returns 400
   - Test response includes success: false
   - Test response includes descriptive error message

5. **Integration**:
   - Test that contact routes are registered in app.js
   - Test that controller is properly connected to routes

### Test Execution

**Running Tests**:
```bash
# Backend tests
cd quiz-api
npm test

# Frontend tests (if test framework is set up)
cd fornt
npm test
```

**Continuous Integration**:
- All tests should pass before merging changes
- Property tests provide confidence in correctness across many scenarios
- Unit tests provide quick feedback on specific functionality

### Manual Testing Checklist

While automated tests provide comprehensive coverage, manual testing should verify:

1. Visual appearance matches existing quiz page styling
2. Navigation between pages works smoothly
3. Form is usable and intuitive
4. Error messages are clear and helpful
5. Success confirmation is satisfying and clear
6. Mobile responsiveness (if applicable)
