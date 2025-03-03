# **Creating API Endpoints for Express REST** 🚀

This guide explains how to set up **API endpoints** for logging device data in an Express application using **controllers, schemas, and services**.

---

## **📦 Step 1: Install Dependencies**
First, ensure you have the required packages installed:

```bash
npm install express zod @asteasolutions/zod-to-openapi
```

For testing, install Jest and Supertest:

```bash
npm install --save-dev jest supertest
```

---

## **📂 Project Structure**
```
/src
 ├── modules/
 │    ├── log/
 │    │    ├── log.controller.ts
 |    |    ├── log.controller.test.ts
 │    │    ├── log.routes.ts
 │    │    ├── log.schema.ts
 |    |    ├── log.schema.test.ts
 │    │    ├── log.service.ts
 |    |    ├── log.service.test.ts
 ├── server.ts
 ├── schema.ts
```

---

## **📝 Step 2: Define Schema (`log.schema.ts`)**
We use **Zod** to validate incoming logs and extend it for OpenAPI documentation.

```typescript
import { z } from "zod";
import { DeviceData } from "../device/device.schema";
import { extendZodWithOpenApi } from "@asteasolutions/zod-to-openapi";

extendZodWithOpenApi(z);

export const ErrorLog = z.object({
    Message: z.any().nullable().openapi({ description: "Error message" }),
    Source: z.any().nullable().openapi({ description: "Source of the error" }),
    Details: z.any().nullable().openapi({ description: "Details of the error" }),
}).openapi({ title: "ErrorLog" });

export const Log = z.object({
    Id: z.string().nullable().openapi({ description: "Unique identifier for the log" }),
    Level: z.string().nullable().openapi({ description: "Log level (e.g., 'info', 'error')" }),
    AppEUI: z.string().nullable().openapi({ description: "Application EUI" }),
    DevEUI: z.string().nullable().openapi({ description: "Device EUI" }),
    Payload: DeviceData.nullable().openapi({ description: "Payload of the log" }),
    Error: ErrorLog.nullable().openapi({ description: "Error details" }),
}).openapi({ title: "Log" });

export type LogType = z.infer<typeof Log>;
export type ErrorLogType = z.infer<typeof ErrorLog>;
```

Add the schema to `schema.ts`:

```typescript
export * from "./modules/log/log.schema";
```

---

## **🔧 Step 3: Implement Service (`log.service.ts`)**
The service handles log processing and storage.

```typescript
import { LogType } from "./log.schema";

export const logService = {
  log: async (log: LogType) => {
    console.log("📜 Log received:", log);
    // TODO: Store in a database or external system
  },
};
```

---

## **🌐 Step 4: Implement Controller (`log.controller.ts`)**
We create a controller to handle HTTP requests.

```typescript
import { Request, Response } from "express";
import { Log } from "./log.schema";
import { logService } from "./log.service";

export const postDeviceLog = async (req: Request, res: Response) => {
  try {
    const log = Log.parse(req.body);
    await logService.log(log);
    return res.status(201).json({ message: "Log received successfully." });
  } catch (error) {
    return res.status(400).json({ message: "Invalid log data." });
  }
};
```

---

## **🚏 Step 5: Define Routes (`log.routes.ts`)**
This sets up routes for **HTTP (`POST /api/log`)**.

```typescript
import { Router } from "express";
import { postDeviceLog } from "./log.controller";

const router = Router();

/**
 * @swagger
 * /api/log:
 *   post:
 *     tags:
 *       - Log
 *     summary: Received the device log information.
 *     requestBody:
 *       description: Log information
 *       content:
 *         application/json:
 *           schema:
 *             $ref: '#/components/schemas/Log'
 *     responses:
 *       201:
 *         description: Device log received successfully and stored successfully.
 *       400:
 *         description: Invalid device log data.
 *       500:
 *         description: Internal server error.
 */
router.post("/log", postDeviceLog);

export default router;
```

---

## **🚀 Step 6: Initialize Server (`server.ts`)**

```typescript
import express from "express";
import logRoutes from "./modules/log/log.routes";

const app = express();
app.use(express.json());
app.use("/api", logRoutes);

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server is running on port ${PORT}`);
});

export { app };
```

---

## **✅ Summary**
| Feature  | Status  |
|----------|---------|
| **Handles HTTP logs (`POST /api/log`)** | ✅ |
| **Validates logs using `Zod`** | ✅ |
| **Supports unit testing with Jest & Supertest** | ✅ |

Now your Express app **supports logging via HTTP** seamlessly! 🚀