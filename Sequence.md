```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant System
    User->>System: Select "Gym" page in the website
    activate User
    activate System
    User->>System: Scroll down to 'Workout Advisor' option
    User->>System: Provide name, age, and gender
    User->>System: Click on the next button
    alt Data provided
        User->>System: Provide height, weight, and preferred activity
        User->>System: Click on the generate button
        System->>System: Evaluate user data and generate a workout plan
        System-->>User: Display the newly created workout plan
        User->>System: Review the generated workout plan
    else Data not provided
        User->>System: System asks for all details (name, age, gender, height, weight, preferred activity)
    end
    deactivate User
    deactivate System
```