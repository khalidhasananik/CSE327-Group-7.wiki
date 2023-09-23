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