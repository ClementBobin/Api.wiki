### Introduction
This documentation provides a guide on how to use Zod, a TypeScript-first schema declaration and validation library, in a Node.js API application. We will also extend Zod with OpenAPI capabilities using the `@asteasolutions/zod-to-openapi` package to generate OpenAPI documentation.

### Prerequisites
- Node.js installed
- TypeScript installed
- Basic knowledge of TypeScript and Node.js

### Installation
First, install the necessary packages:

```sh
npm install zod @asteasolutions/zod-to-openapi
```

### Creating Zod Schemas

Zod allows you to define schemas for your data, which can be used to validate incoming requests and ensure they conform to the expected structure. Here is an example of how to create and use Zod schemas in a Node.js API application.

#### Example: User Schema

```typescript
import { z } from "zod";
import { extendZodWithOpenApi } from "@asteasolutions/zod-to-openapi";

// Extend Zod with OpenAPI
extendZodWithOpenApi(z);

// Zod schema for User
const UserSchema = z.object({
    id: z.string().uuid().openapi({ description: "Unique identifier for the user" }),
    name: z.string().min(1).openapi({ description: "Name of the user" }),
    email: z.string().email().openapi({ description: "Email address of the user" }),
    createdAt: z.string().datetime().openapi({ description: "Account creation timestamp" }),
}).openapi({ title: "User" });

// TypeScript type inferred from Zod schema
type UserType = z.infer<typeof UserSchema>;

// Example usage in an API endpoint
const createUser = (req, res) => {
    try {
        // Validate request body against UserSchema
        const userData: UserType = UserSchema.parse(req.body);
        // Proceed with creating the user
        res.status(201).json({ message: "User created successfully", user: userData });
    } catch (e) {
        res.status(400).json({ error: e.errors });
    }
};
```

### Why Use Zod?

- **Type Safety**: Zod provides TypeScript types inferred from your schemas, ensuring type safety throughout your application.
- **Validation**: Zod schemas validate data at runtime, catching errors early and improving the reliability of your application.
- **OpenAPI Integration**: With `@asteasolutions/zod-to-openapi`, you can generate OpenAPI documentation directly from your Zod schemas, keeping your documentation in sync with your code.

By using Zod, you can streamline the process of validating and documenting your API, making your development workflow more efficient and robust.