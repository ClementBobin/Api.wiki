# ***WebSocket & HTTP Integration for Logging in Express*** 🚀
This guide explains how to set up ***both HTTP and WebSocket routes*** for logging device data in an Express application using ***controllers, schemas, and services***.

---

## ***📦 Step 1: Install Dependencies***
First, ensure you have the required packages installed:
```bash
npm install express express-ws zod
```
For testing, install Jest and WebSocket clients:
```bash
npm install --save-dev jest supertest ws
```

---

## ***📂 Project Structure***
```
/src
 ├── modules/
 │    ├── log/
 │    │    ├── log.controller.ts
 │    │    ├── log.routes.ts
 │    │    ├── log.schema.ts
 │    │    ├── log.service.ts
 ├── server.ts
 ├── app.ts
```
---
## ***📝 Step 2: Define Schema (`log.schema.ts`)***
We use ***Zod*** to validate incoming logs.
```typescript
import { z } from "zod";

// Define Log schema
export const Log = z.object({
  deviceId: z.string().uuid(),
  timestamp: z.string().datetime(),
  level: z.enum(["info", "warning", "error"]),
  message: z.string().min(1),
});

// Export TypeScript type
export type LogType = z.infer<typeof Log>;
```

---

## ***🔧 Step 3: Implement Service (`log.service.ts`)***</h2>
The service handles log processing and storage.
```typescript
import { LogType } from "./log.schema";

export const logService = {
  log: async (log: LogType) => {
    app.logger.info("📜 Log received:", log);
    // TODO: Store in a database or external system
  },
};
```

---

## ***🌐 Step 4: Implement Controller (`log.controller.ts`)***
We create two controllers:

- ***`postDeviceLog()`*** - Handles both HTTP and WebSocket.</li>
- ***`postDeviceLogWS()`*** - Dedicated for WebSocket.</li>

```typescript
import type { Request, Response } from "express";
import { WebSocket } from "ws";
import { Log } from "./log.schema";
import { logService } from "./log.service";

/**
 * Handles logs via HTTP **or** WebSocket
 */
export const postDeviceLog = async (reqOrWs: Request | WebSocket, resOrMessage?: Response | string) => {
  try {
    if (reqOrWs instanceof Request && resOrMessage instanceof Response) {
      // HTTP Request Handling
      const log = Log.parse(reqOrWs.body);
      await logService.log(log);
      return resOrMessage.status(201).json({ message: "Log received successfully." });
    }

    if (reqOrWs instanceof WebSocket && typeof resOrMessage === "string") {
      // WebSocket Handling
      const log = Log.parse(JSON.parse(resOrMessage));
      await logService.log(log);
      return reqOrWs.send(JSON.stringify({ message: "Log received successfully." }));
    }
  } catch (error) {
    console.error("❌ Invalid log data:", error);

    if (reqOrWs instanceof Request && resOrMessage instanceof Response) {
      return resOrMessage.status(400).json({ message: "Invalid log data." });
    }

    if (reqOrWs instanceof WebSocket) {
      reqOrWs.send(JSON.stringify({ message: "Error: Invalid log data" }));
    }
  }
};

/**
 * Handles logs **only for WebSockets**
 */
export const postDeviceLogWS = (ws: WebSocket, message: string) => {
  postDeviceLog(ws, message);
};
```

---

## ***🚏 Step 5: Define Routes (`log.routes.ts`)***
This sets up routes for both ***HTTP (`POST /api/log`)*** and ***WebSocket (`ws://localhost:3000/api/log`)***.
```typescript
import expressWs from "express-ws";
import { app } from "../../server";
import { postDeviceLog, postDeviceLogWS } from "./log.controller";

const router = app.Router();

/**
 * @swagger
 * /api/log:
 *   post:
 *     tags:
 *       - Log
 *     summary: Receives the device log information.
 */
router.post("/log", postDeviceLog);

// WebSocket route
router.ws("/log", (ws) => {
  app.logger.info("🔌 WebSocket connected on /api/log");

  ws.on("message", (message) => {
    postDeviceLogWS(ws, message.toString());
  });

  ws.on("close", () => console.log("❌ WebSocket closed"));
});

export default router;
```

---

## ***🚀 Step 6: Initialize Server (`server.ts`)***
```typescript
import { app } from '../lib/express';
import logger from '../lib/logger';
import expressWs from "express-ws";
import logRoutes from "./modules/log/log.routes";

// Attach logger to app
app.logger = logger;
expressWs(app); // Enable WebSockets

// Register Routes
app.use("/api", logRoutes);

// Export server for testing and reuse
export { app };
```

---

## ***🛠 Step 7: Testing WebSocket (`websocket.test.ts`)***
```typescript
import WebSocket from "ws";
import { app } from "../src/server";

const server = app.listen(3000);

describe("WebSocket Route", () => {
  let client: WebSocket;

  beforeAll((done) => {
    client = new WebSocket("ws://localhost:3000/api/log");
    client.on("open", () => done());
  });

  afterAll(() => {
    client.close();
    server.close();
  });

  test("should send and receive logs", (done) => {
    client.on("message", (message) => {
      expect(JSON.parse(message.toString())).toEqual({ message: "Log received successfully." });
      done();
    });

    client.send(JSON.stringify({ deviceId: "550e8400-e29b-41d4-a716-446655440000", timestamp: new Date().toISOString(), level: "info", message: "Test log" }));
  });
});
```

---

## ***✅ Summary***

Feature | Status
-- | --
Handles HTTP logs (POST /api/log) | ✅
Handles WebSocket logs (ws://localhost:3000/api/log) | ✅
Uses a shared controller for both HTTP & WS | ✅
Provides a dedicated WebSocket controller | ✅
Validates logs using Zod | ✅
Supports unit testing with Jest & ws | ✅


Now your Express app ***supports both WebSocket and HTTP*** logging seamlessly! 🚀