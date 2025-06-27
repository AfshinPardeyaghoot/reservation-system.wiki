```mermaid 
erDiagram
    USERS ||--o{ CREDENTIALS : has
    USERS {
        int user_id PK
        string name
    }
    CREDENTIALS {
        int credential_id PK
        int user_id FK
        string username
        string password
    }
```