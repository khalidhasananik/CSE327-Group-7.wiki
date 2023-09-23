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