# C4 Level 4: Code, user entity

This level shows the one domain entity in the code. It is for developers. The project has one
Mongoose model, `User`, so this is the only class diagram. Field values are not shown.

```mermaid
classDiagram
    class User {
        +string name
        +string email unique
        +string password bcrypt hash
        +Date createdAt
        +Date updatedAt
        +matchPassword(plain) boolean
    }
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| User | Entity (Mongoose model) | Mongoose 9, bcryptjs | One account: name, unique email, hashed password, timestamps |

## Relationships

Not applicable: the project has one entity and no relations between entities.

**Evidence:** `MERN_Boilerplate/server/models/user.model.js`
