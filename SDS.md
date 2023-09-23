## USE CASE DIAGRAM
![image](https://github.com/khalidhasananik/CSE327-Group-7/assets/83982215/2b034033-6eb6-40ce-ad56-7cc037f194c5)

```mermaid
sequenceDiagram
    participant User
    participant System
    User->>Application/Website: Open Application/Website
    User->>Application/Website: Select "Sign Up"
    Application/Website->>User: Present Sign-up Form
    User->>Application/Website: Submit Sign-up Form
    Application/Website->>System: Validate User Credentials
    alt Validation Succeeds
        System->>Application/Website: Log User In
        Application/Website->>User: Grant Access to Profile and Features
    else Validation Fails
        System->>Application/Website: Display Error Message
        Application/Website->>User: Prompt User to Re-enter Information
    end
```