| Use Case Name: Sign Up |
| ------------- |
| ACTOR: USER   |

Scenario:
   - The user opens the application or website.
   - The user selects the "Sign Up" option.
   - The system presents a registration form.
   - The user enters their personal information, such as name, email, and password.
   - The user submits the registration form.
   - The system validates the information provided (e.g., checks for valid email format).
   - If validation succeeds, the system creates a new user account.
   - The system sends a confirmation email to the user.
   - The user clicks the link in the confirmation email to verify their email address.
   - The system confirms the email address and activates the user's account.
   - The user is now registered and logged in.
 
Preconditions:
- The user has access to the application or website.
- The user selects the "Sign Up" option.
- The user has a valid email address.
 
Postconditions:
- The user's account is created and activated.
- The user is logged into the application or website.
- The user can access their profile and use the application's features.
 
Exceptions:
- If the user provides invalid information (e.g., an invalid email format or a password that doesn't meet the requirements), the system displays an error message and prompts the user to correct the data.
- If the user fails to verify their email within a specified time frame or the verification link is invalid, the system may deactivate the account temporarily or prompt the user to request a new verification email.