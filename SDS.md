## USE CASE DIAGRAM
![Untitled Workspace (1)](https://github.com/khalidhasananik/CSE327-Group-7/assets/83982215/ad45016d-2197-4a16-b945-8bc84d5d0fd2)

## EXPANDED USE CASES

### Use Case Name: Sign Up

**Actors :** `User`

**Scenario:**

- The user opens the application or website.
- The user selects the "Sign Up" option.
- The system presents a sign-up form.
- The user submits the sign-up form.
- The system validates the user's credentials (email/username and password).
- If validation succeeds, the system logs the user into their account.
- The user gains access to their profile and application features.

**Preconditions:**

- The user has access to the application or website.

**Postconditions:**

- The user is logged into the application or website.
- The user can access their profile and use the application's features.

**Exceptions:**

- If the user provides existing login credentials (e.g., email/username), the system displays an error message and prompts the user to re-enter their information.

### Use Case Name: Login

**Actors:** `Members`, `Employee`

**Scenario:**

- The user opens the application or website.
- The user selects the "Log In" option.
- The system presents a login form.
- The user enters their email/username and password.
- The user submits the login form.
- The system validates the user's credentials (email/username and password).
- If validation succeeds, the system logs the user into their account.
- The user gains access to their profile and application features.

**Preconditions:**

- The user has access to the application or website.
- The user has a registered account.
- The user knows their login credentials (email/username and password).

**Postconditions:**

- The user is logged into the application or website.
- The user can access their profile and use the application's features.

**Exceptions:**

- If the user provides incorrect login credentials (e.g., wrong email/username or password), the system displays an error message and prompts the user to re-enter their information.

### Use Case Name: View Dashboard

**Actor:** `Registered Members`

**Scenario:**

- User opens the application or website.
- Members log into their accounts.
- Members are directed to their personalized dashboard on the website.
- The dashboard displays various elements of personalized information for the members, like the following:

  - User's information (name, email, phone number, etc.)
  - User's membership status (e.g., active, inactive, etc.)
  - User's membership expiration date (if applicable)
  - Workout plans.

- Members interact with the dashboard as needed, viewing or updating information.

**Preconditions:**

- The member must have a registered account and be logged in.
- The gym's website must be accessible via a web browser.
- Appropriate authentication measures should be in place to ensure secure access to the dashboard.

**Postconditions:**

- The member can interact with various dashboard components to view or update their information.
- Any changes to goals, workouts, or registrations are saved to the member's account on the gym's website.

**Exceptions:**

- If the member is not logged in, they cannot access the dashboard.

### Use Case Name: View prices

**Actor :** `User`

**Scenario:**

- The User accesses the website either as a logged-in member or a potential customer.
- The User navigates to the "Restaurant," “Gym," or “Parlor” section, where the services and the menu are listed.
- The System displays a list of services, their names, descriptions, and prices.
- The User can browse the list and view the prices associated with each service or food menu.

**Preconditions:**

- The User may or may not be logged.
- There should be services with prices listed in the system.

**Postconditions:**

- The User can view the prices of services or the food menu.
- The User can make informed decisions about which service they would like to select.

**Exceptions:**

- If the User is not logged in, the System does not display any member-specific discounts or promotions, only standard prices.
- If there are no services listed (e.g., the system is temporarily empty), the System informs the User that there are no menu or service available to display.

### Use Case Name: Get Workout Plans

**Actor :** `User`

**Scenario:**

- User selects the "Gym" option.
- User goes to the ‘Workout Advisor’ option
- User provides a name and appropriate data for the new workout plan.
- User reviews the workout plan.
- User saves the workout plan.

**Preconditions:**

- The website must be running on the user's device.

**Postconditions:**

- A new workout plan is created and displayed to the user.

**Exceptions:**

- No new workout plan is created if the user cancels the process before saving.
- If there are issues with the website's server, the workout plan may not be saved successfully.

### Use Case Name: Give Feedback

**Actor:** `Registered User`

**Scenario:**

- The User logs into the website.
- The User selects the program they want to provide feedback for.
- The User chooses the "Give Feedback" option.
- The System displays a feedback form with fields for rating and comments.
- The User provides their feedback, including a rating and optional comments.
- The User submits the feedback.
- The System records the feedback and associates it with the selected program.
- The System notifies the User that their feedback has been successfully submitted.

**Preconditions:**

- The User must have a registered account.
- The User must be logged into the System.

**Postconditions:**

- The User's feedback is recorded and associated with the selected program.
- The System stores the feedback for analysis and improvement purposes.

**Exceptions:**

- If the User is not logged in, the System prompts them to log in before they can provide feedback.
- If there are issues with the application's server, the feedback may not be saved successfully.

### Use Case Name: Manage Employee and Member Details

**Actor :** `Manager`

**Scenario:**

- The Manager logs into the admin panel of the website.
- The Manager navigates to the "Members" or "Employee" section.
- The System displays a list of members or employee details.
- The Manager can search for members/employees by name, ID, or other criteria.
- The Manager selects one of the following options:

  - Edit:

    - The Manager can view and edit member details, including name, contact information, and membership status.

  - Delete:

    - The record gets deleted from the system.

**Preconditions:**

- The Manager must be logged into the website.
- There should be existing member and employee records in the system.

**Postconditions:**

- The Manager can manage member and employee details as needed.
- Member and employee information can be updated or modified.
- Member or employee accounts can be deleted if necessary.

**Exceptions:**

- If there are no members or employees to manage, the System informs the Manager that there are no members or employees in the system.
- If there is an error while retrieving or updating member or employee details (e.g., server error or data corruption), the System informs the Manager of an error and prompts them to try again later.

### Use Case Name: Get Customer / User Details

**Actor :** `Manager`

**Scenario:**

- Manager interacts with the system by logging in or accessing their profile.
- Manager requests to view customer details.
- The system retrieves and displays the customer's details, which may include:
  - Name
  - Email
  - Contact information
  - Membership status
  - Activity history
- Manager reviews the details.

**Preconditions:**

- The Manager is either logged in or has provided valid authentication.
- User details exist in the system (e.g., the User has successfully registered).
- The Manager has access to the requested user details.

**Postconditions:**

- The Manager may choose to update or modify their details.
- The Manager may choose to delete their account.
- The Manager may choose to deactivate their account.

**Exceptions:**

- If the Manager is not logged in and does not provide valid authentication, the system denies access and displays an error message.
- If the requested user details cannot be found in the system (e.g., due to a database error or non-existent user), the system displays an error message indicating the unavailability of user details.

### Use Case Name: Add Discounts for Members

**Actor :** `Manager`

**Scenario:**

- Manager logs into the system.
- Manager navigates to the "Members" section.
- Manager selects the "Edit" option.
- Manager enters the details of the new discount.
- Manager reviews the discount information.
- Manager confirms and saves the new discount.

**Preconditions:**

- The manager must have authorized access to the system.
- The system must be running and accessible.

**Postconditions:**

- The new discount is added to the system and is applied to the customer account.

**Exceptions:**

- If the manager is not logged in, they cannot access the "Members" section.
- The discount may not be saved successfully if there are issues with the system's server or database.

### Use Case Name: Add or Remove Reservation

**Actor:** `User`, `Manager`

**Scenario (Adding Reservation):**

- Customer opens the desired site
- Customers logs into their account.
- Customer selects the "Add Reservation" option.
- Customer specifies the date and time for the reservation.
- Customer provides any additional details.
- Customer reviews the reservation details.
- Customer confirms and saves the reservation.

**Scenario (Removing Reservation):**

- Customer opens the reservation application.
- Customers log into their accounts.
- Customer selects the "My Reservations" option.
- Customers view a list of their existing reservations.
- Customer selects the reservation they want to remove.
- Customer confirms the removal of the reservation.

**Preconditions:**

- The customer must have a registered account and be logged in.
- The customer must have an internet connection and a functional device to view the website.
- For removing reservations, the customer must have at least one existing reservation.

**Postconditions (Adding Reservation):**

- A new reservation is created and stored in the system.
- The customer can view and manage the reservation in their account.
- The customer may receive a confirmation email or notification with the reservation details.

**Postconditions (Removing Reservation):**

- The selected reservation is permanently deleted from the system.
- The customer's list of reservations is updated to exclude the removed reservation.

**Exceptions:**

- If the customer is not logged in, they cannot add or remove reservations.
- If the customer provides incomplete or invalid information when adding a reservation, the system should prompt them to correct the details.
- No new reservation is created if the customer cancels the process before saving the reservation.

### Use Case Name: View Reservation

**Actor :** `Employee`

**Scenario:**

- The User logs into the Admin Panel.
- The User navigates to the "Reservations" section.
- The System retrieves and displays a list of reservations made by the Customers.
- The User can filter or sort the reservation list by criteria such as date or type.
- The System displays detailed reservation information, including date, time, name, and phone number.

**Preconditions:**

- The User must be logged into the Admin Panel.

**Postconditions:**

- The user can view the reservations.
- The User can filter and sort the reservations list as desired.
- The User can view detailed information for a selected reservation.

**Exceptions:**

- If the User is not logged in, the System prompts the User to log in before they can view reservations.
- If there are no reservations to display, the System informs the User that there are no reservations to view.

### Use Case Name: View Feedback

**Actor :** `Employee`

**Scenario:**

- The User logs into the website.
- The User navigates to the "Feedback" section.
- The System retrieves and displays a list of feedback provided by customers
- The User can filter or sort the feedback list by criteria such as date or rating.
- The System displays detailed feedback, including ratings and comments.

**Preconditions:**

- The User must be logged into the System.
- There should be existing feedback provided by Registered members.

**Postconditions:**

- The User can view feedback provided by customers.
- The User can filter and sort the feedback list as desired.
- The User can view detailed feedback for a selected entry.

**Exceptions:**

- If the User is not logged in, the System prompts the User to log in before they can view feedback.
- If no feedback is available to display, the System informs the User that there is no feedback to view.

## SEQUENCE DIAGRAM

### Khalid (Use Case: Give Feedback)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant S as System
    U->>S: Log into the website
    activate U
    activate S
        S->>S: Activate User's session
        U->>S: Select a site for feedback
        U->>S: Choose "Give Feedback" option
        alt User is not logged in
            S->>U: Prompt to log in
        else User is logged in
            S->>U: Display feedback form with rating and comments fields
            U->>S: Provide feedback (rating and comments)
            U->>S: Submit feedback
            S->>S: Save feedback data
            activate S
                alt Feedback saved successfully
                    S->>U: Notify that feedback has been successfully submitted
                else Issues with the server
                    S->>U: Notify about server issues, feedback not saved
                end
            deactivate S
        end
        S->>S: Deactivate User's session
    deactivate S
    deactivate U
```

### Benzamin (Use Case: Get Workout Plans)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant S as System
    U->>S: Select "Gym" page in the website
    activate U
    activate S
    U->>S: Scroll down to 'Workout Advisor' option
    U->>S: Provide name, age, and gender
    U->>S: Click on the next button
    alt Data provided
        U->>S: Provide height, weight, and preferred activity
        U->>S: Click on the generate button
        S->>S: Evaluate user data and generate a workout plan
        S-->>U: Display the newly created workout plan
        U->>S: Review the generated workout plan
    else Data not provided
        U->>S: System asks for all details (name, age, gender, height, weight, preferred activity)
    end
    deactivate U
    deactivate S
```

### Rion (Use Case: View Reservations) 

```mermaid
sequenceDiagram
    autonumber
    actor E as User
    participant S as System
    E->>S: Log into the Admin Panel
    activate E
    activate S
    E->>S: Navigate to "Reservations" section
    E->>S: System retrieves and displays a list of reservations
    alt Reservations exist
        E->>S: Filter or sort reservations list (by date, reservation type, etc.)
        E->>S: Select a reservation
        S->>S: Display detailed reservation information (date, time, name, phone number)
    else No reservations
        S-->>E: Inform the User that there are no reservations to view
    end
    deactivate E
    deactivate S
```

### Juthi (Use Case: Add Discount) 

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant System
    User->>System: Logs into the system
    activate User
    activate System
    User->>System: Navigates to "Members" section
    User->>System: Select "Edit" option for a customer
    User->>System: Enter discount details
    User->>System: Review the discount information
    alt Discount details are valid
        User->>System: Confirm and save the new discount
        System-->>User: Show success message
    else Discount details are invalid
        System-->>User: Notify the User about invalid discount details
    end
    deactivate User
    deactivate System
```

### Sumaiya (Use Case: Manage Member/Employee details) 


```mermaid
sequenceDiagram
    autonumber
    actor User
    participant System
    User->>System: Log into the Admin Panel
    activate User
    activate System
    User->>System: Navigate to "Members" or "Employees" section
    User->>System: System displays a list of all members/employee details
    User->>System: Manager selects one of the following options: Edit or Delete
    alt Edit selected
        User->>System: Manager selects a member/employee record to edit
        alt Edit successful
            User->>System: Update or modify member/employee details
            System-->>User: Confirm successful update
        else Edit unsuccessful
            System-->>User: Notify Manager about the editing error
        end
    else Delete selected
        alt Delete successful
            User->>System: Delete member/employee record
            System-->>User: Confirm successful deletion
        else Delete unsuccessful
            System-->>User: Notify Manager about the deletion error
        end
    end
    deactivate User
    deactivate System
```
## CLASS DIAGRAM
![class diagram](https://github.com/khalidhasananik/CSE327-Group-7/assets/83982215/6113ee24-7404-48c3-9a7a-ca449c8238dc)

### For a better view, check out the PDF.
[class diagram.pdf](https://github.com/khalidhasananik/CSE327-Group-7/files/12709568/class.diagram.pdf)


