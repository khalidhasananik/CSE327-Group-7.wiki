## USE CASE DIAGRAM
![image](https://github.com/khalidhasananik/CSE327-Group-7/assets/83982215/2b034033-6eb6-40ce-ad56-7cc037f194c5)

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant S as System
    U->>S: Log into the website
    activate U
    activate S
        S->>S: Activate User's session
        U->>S: Select a program for feedback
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