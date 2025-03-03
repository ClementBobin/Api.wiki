# Prisma Documentation

## Prisma Schema

Prisma schema is the central configuration file for your Prisma setup. It defines your data model, the database connection, and the Prisma Client generator.

```prisma
// schema.prisma
generator client {
    provider = "prisma-client-js"
}

datasource db {
    provider = "postgresql"
    url      = env("DATABASE_URL")
}

model User {
    id    Int     @id @default(autoincrement())
    email String  @unique
    name  String?
}
```

## Seeding the Database

To seed your database with initial data, you can use the following script:

```javascript
import prisma from '../lib/PrismaClient';
import { faker } from '@faker-js/faker';

async function main() {
    await seedUsers();
    await seedPosts();
    console.log('Seeding completed!');
}

async function seedUsers() {
    await prisma.user.createMany({
        data: Array.from({ length: 10 }, () => ({
            id: faker.datatype.uuid(),
            email: faker.internet.email(),
            name: faker.name.findName(),
        })),
    });
}

async function seedPosts() {
    const users = await prisma.user.findMany();
    await prisma.post.createMany({
        data: Array.from({ length: 20 }, () => ({
            id: faker.datatype.uuid(),
            title: faker.lorem.sentence(),
            content: faker.lorem.paragraph(),
            authorId: faker.helpers.arrayElement(users).id,
        })),
    });
}

main()
    .then(() => console.log("Seeding completed!"))
    .catch((e) => console.error(e))
    .finally(() => prisma.$disconnect());
```

## Prisma Client

Prisma Client is an auto-generated and type-safe query builder for Node.js & TypeScript. It is generated based on your Prisma schema.

```javascript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

export default prisma;
```

## Prisma Accelerate

Prisma Accelerate is a caching layer that improves the performance of your Prisma queries. It helps in reducing the load on your database by caching the results of your queries.

### Example Usage

```javascript
import { PrismaClient } from '@prisma/client';
import { withAccelerate } from '@prisma/extension-accelerate';

// 1. Extend your Prisma Client with the Accelerate extension
const prisma = new PrismaClient().$extends(withAccelerate());

// 2. Use cache with a different strategy
const posts = await prisma.post.findMany({
    cacheStrategy: { 
        ttl: 60, // Consider data fresh for 60 seconds
        swr: 120 // Serve stale data for up to 120 seconds while fetching fresh data
    }
});
```
## Prisma Pulse

Prisma Pulse is an event-driven, real-time experience that keeps your services in sync. It allows you to react to changes in your database in real-time.

### Build real-time, event-driven applications with Prisma Pulse

HTTP requests resulting in reads and writes to your database is straightforward with Prisma ORM. But what if you wanted to trigger specific code based on events or only run a given function based on changes to your database?

With Pulse, you can reliably stream database changes directly to your application! No need to constantly poll the database for changes or set up complex infrastructure to achieve this.

Pulse extends your Prisma Client, giving you an API that allows you to react to database changes as they happen with the same, great developer experience of Prisma ORM.

```javascript
import { PrismaClient } from '@prisma/client';
import { withPulse } from '@prisma/extension-pulse';

// Extend your Prisma Client with the Pulse extension
const prisma = new PrismaClient().$extends(
    withPulse({ apiKey: process.env.PULSE_API_KEY })
);

// You're now ready to develop real-time features with Pulse!
const stream = await prisma.user.stream();

for await (const event of stream) {
        console.log('Received database event:', event);
}
```

#### Simplify event-driven workflows

Remove the need for complicated scheduling and queues and let events arrive directly from your database.

```javascript
// Stream new orders on the `Order` model in real-time
const stream = await prisma.order.stream({
    create: {},                // This stream will include any Order.create event.
    name: 'order-create-events' // Name is optional, but allows you to stop and restart the stream without losing any events.
});

for await (let event of stream) {
    const { orderId, orderItems } = event.created;
    
    // Update the inventory
    await updateExternalInventoryFromOrder({ orderId, orderItems });
}
```

### Build real-time experiences

When someone sends a chat message through your app, it’s critical that it’s delivered quickly. Power any real-time functionality with Pulse as the database-event engine.

```javascript
// Stream new comments on the `Comment` model in real-time
const stream = await prisma.comment.stream({
    create: { read: false }, // This stream will include any Comment.create event.
});

for await (let event of stream) {
    const { postId, content, authorId } = event.created;
    
    // Notify the post author about the new comment
    await notifyPostAuthor({ postId, content, authorId });
}
```

### Keep services in sync

Synchronize data to external services when your data changes without cluttering your code with extra API calls.

```javascript
// Stream updated products on the `Product` model in real-time
const stream = await prisma.product.stream({
    update: {},                // This stream will include any Product.update event.
    name: 'product-update-events' // Name is optional, but allows you to stop and restart the stream without losing any events.
});

for await (let event of stream) {
    const { id, price } = event.updated;
    
    // Update the product price in an external system
    await updateExternalProductPrice({ id, price });
}
```

## Prisma CLI Commands

- `prisma init`: Initializes a new Prisma project.
- `prisma generate`: Generates Prisma Client based on the schema.
- `prisma migrate dev`: Applies pending migrations in development.
- `prisma migrate deploy`: Applies pending migrations in production.
- `prisma studio`: Opens Prisma Studio, a GUI for your database.
- `prisma db pull`: Pulls the database schema into the Prisma schema file.
- `prisma db push`: Pushes the Prisma schema to the database.

For more detailed information, refer to the [Prisma documentation](https://www.prisma.io/docs).
