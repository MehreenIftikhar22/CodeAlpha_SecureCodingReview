### Project: Secure Coding Review

#### Overview
This repository documents the security audit performed on the authentication module of my project. The objective was to identify potential security vulnerabilities and validate against industry best practices.

#### Audit Summary
* **Module Reviewed:** `authController.js`
* **Focus Area:** Authentication logic, password handling, and input validation
* **Methodology:** Manual static code analysis and security inspection

#### Findings & Observations

**1. Strengths**
* **Password Protection:** The implementation of `bcryptjs` ensures that sensitive user passwords are encrypted.
* **Role Validation:** The controller enforces strict validation for user roles, which mitigates unauthorized access.
* **Secure Authentication:** The use of `jsonwebtoken` (JWT) confirms that the application follows standard secure session management.

**2. Recommendations**
* **Enhanced Error Handling:** Refine server-side error responses to prevent the leakage of sensitive technical information.
* **Rate Limiting:** Implement rate limiting on signup/login endpoints to defend against brute-force attacks.

#### Code Implementation Review
The following code snippet from `authController.js` highlights the implementation of secure password hashing:

```javascript
// Hash password using bcrypt (10 salt rounds for security)
const hashedPassword = await bcrypt.hash(password, 10);
