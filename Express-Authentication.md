This will provides a comprehensive guide to implementing various authentication methods in an Express API. Each method is implemented as middleware and can be used to secure your API routes. The authentication methods covered include:

1. **API Key Authentication** (via headers, cookies, or query parameters)
2. **HTTP Basic Authentication**
3. **Bearer Token Authentication**
4. **OAuth2 Flows**:
   - Implicit Flow
   - Password Flow
   - Authorization Code Flow

Each method is explained with its implementation, usage, and a comparison of security levels and use cases.

---

## Table of Contents

1. [API Key Authentication](#1-api-key-authentication)
2. [HTTP Basic Authentication](#2-http-basic-authentication)
3. [Bearer Token Authentication](#3-bearer-token-authentication)
4. [OAuth2 Flows](#4-oauth2-flows)
   - [Implicit Flow](#implicit-flow)
   - [Password Flow](#password-flow)
   - [Authorization Code Flow](#authorization-code-flow)
5. [Authentication Methods Comparison](#authentication-methods-comparison)
6. [Usage Example](#usage-example)

---

## 1. API Key Authentication

### Overview
API Key Authentication is a simple method where a client provides an API key to authenticate requests. The key can be sent via headers, cookies, or query parameters.

### Implementation

```ts
import { Request, Response, NextFunction } from 'express';

const API_KEY = process.env.API_KEY;

export const apiKeyAuth = (req: Request, res: Response, next: NextFunction) => {
  const key = req.header('x-api-key') || req.query.api_key || req.cookies.api_key;

  if (!key || key !== API_KEY) {
    return res.status(401).json({ message: 'Unauthorized: Invalid API Key' });
  }

  next();
};
```

---

## 2. HTTP Basic Authentication

### Overview
HTTP Basic Authentication sends a username and password in the `Authorization` header. It is simple but should only be used over HTTPS.

### Implementation

```ts
import { Request, Response, NextFunction } from 'express';
import auth from 'basic-auth';

const USERNAME = 'admin';
const PASSWORD = 'password';

export const basicAuth = (req: Request, res: Response, next: NextFunction) => {
  const credentials = auth(req);

  if (!credentials || credentials.name !== USERNAME || credentials.pass !== PASSWORD) {
    res.set('WWW-Authenticate', 'Basic realm="Access to the API"');
    return res.status(401).json({ message: 'Unauthorized: Invalid credentials' });
  }

  next();
};
```

---

## 3. Bearer Token Authentication

### Overview
Bearer Token Authentication uses a token (usually a JWT) sent in the `Authorization: Bearer` header. It is stateless and secure when used over HTTPS.

### Implementation

```ts
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';

export const bearerAuth = (req: Request, res: Response, next: NextFunction) => {
  const token = req.header('Authorization')?.split(' ')[1];

  if (!token) {
    return res.status(401).json({ message: 'Unauthorized: Missing token' });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!);
    req.user = decoded;
    next();
  } catch (err) {
    return res.status(403).json({ message: 'Forbidden: Invalid token' });
  }
};
```

---

## 4. OAuth2 Flows

### Overview
OAuth2 is an industry-standard protocol for authorization. It supports multiple flows, each suited for different use cases.

---

### Implicit Flow

#### Overview
The Implicit Flow is used for client-side applications. The access token is returned directly to the client.

#### Implementation

```ts
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';

export const oauth2ImplicitAuth = (req: Request, res: Response, next: NextFunction) => {
  const token = req.query.access_token as string;

  if (!token) {
    return res.status(401).json({ message: 'Unauthorized: Missing access token' });
  }

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET!);
    req.user = decoded;
    next();
  } catch (err) {
    return res.status(403).json({ message: 'Forbidden: Invalid access token' });
  }
};
```

---

### Password Flow

#### Overview
The Password Flow is used when the client exchanges a username and password for an access token.

#### Implementation

```ts
import { Request, Response, NextFunction } from 'express';
import jwt from 'jsonwebtoken';

export const oauth2PasswordAuth = (req: Request, res: Response, next: NextFunction) => {
  const { username, password } = req.body;

  if (username !== 'admin' || password !== 'password') {
    return res.status(401).json({ message: 'Unauthorized: Invalid credentials' });
  }

  const token = jwt.sign({ username }, process.env.JWT_SECRET!, { expiresIn: '1h' });
  res.json({ access_token: token });
};
```

---

### Authorization Code Flow

#### Overview
The Authorization Code Flow is the most secure OAuth2 flow. It involves redirecting the user to an OAuth provider for authentication.

#### Implementation

```ts
import passport from 'passport';
import { Strategy as OAuth2Strategy } from 'passport-oauth2';

passport.use(new OAuth2Strategy({
  authorizationURL: 'https://provider.com/oauth2/auth',
  tokenURL: 'https://provider.com/oauth2/token',
  clientID: process.env.CLIENT_ID!,
  clientSecret: process.env.CLIENT_SECRET!,
  callbackURL: 'http://localhost:3000/auth/callback'
}, (accessToken, refreshToken, profile, done) => {
  return done(null, profile);
}));

export const oauth2AuthCode = passport.authenticate('oauth2', { session: false });
```

---

## Authentication Methods Comparison

| Method                     | Security Level | Use Case                          | Pros                                      | Cons                                      |
|----------------------------|----------------|-----------------------------------|-------------------------------------------|-------------------------------------------|
| API Key (Cookies/Headers/Query) | Low            | Public APIs                       | Simple, easy to implement                 | Keys can be shared or stolen              |
| HTTP Basic                 | Low            | Internal APIs                     | Simple, widely supported                  | Exposes credentials in every request      |
| Bearer Token               | Medium         | API access with tokens            | Stateless, secure with HTTPS              | Tokens can be intercepted                 |
| OAuth2 Implicit Flow       | Medium         | Client-side apps                  | No server-side token storage              | Tokens exposed in URLs                    |
| OAuth2 Password Flow       | Medium         | Trusted first-party apps          | Simple for first-party apps               | Exposes credentials to the client         |
| OAuth2 Authorization Code  | High           | Third-party authentication        | Secure, industry standard                 | Complex implementation                    |

---

## Usage Example

```ts
import { app } from '../lib/express';
import {
  apiKeyAuth,
  basicAuth,
  bearerAuth,
  oauth2ImplicitAuth,
  oauth2PasswordAuth,
  oauth2AuthCode,
} from './auth';

// API Key Authentication
app.get('/api-key-route', apiKeyAuth, (req, res) => {
  res.json({ message: 'Protected by API Key' });
});

// HTTP Basic Authentication
app.get('/basic-auth-route', basicAuth, (req, res) => {
  res.json({ message: 'Protected by HTTP Basic Auth' });
});

// Bearer Token Authentication
app.get('/bearer-auth-route', bearerAuth, (req, res) => {
  res.json({ message: 'Protected by Bearer Token' });
});

// OAuth2 Implicit Flow
app.get('/oauth2-implicit-route', oauth2ImplicitAuth, (req, res) => {
  res.json({ message: 'Protected by OAuth2 Implicit Flow' });
});

// OAuth2 Password Flow
app.post('/oauth2-password-route', oauth2PasswordAuth, (req, res) => {
  res.json({ message: 'Protected by OAuth2 Password Flow' });
});

// OAuth2 Authorization Code Flow
app.get('/oauth2-auth-code-route', oauth2AuthCode, (req, res) => {
  res.json({ message: 'Protected by OAuth2 Authorization Code Flow' });
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

---

This wiki provides a modular and secure way to implement authentication in your Express API. Choose the method that best fits your application's requirements and follow best practices for security.