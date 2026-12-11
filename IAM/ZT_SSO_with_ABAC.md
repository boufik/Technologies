# ZT-SSO with ABAC: Explained with a Running Example

Paper: `Kaltenböck, Murturi, Dustdar, "A Zero Trust Single Sign-On Framework with Attribute-Based Access Control", CBI 2024`.


## The running scenario: Thessaloniki Smart City

| Role | Concrete example | Address (domain) |
|---|---|---|
| Subject / User | Thomas, engineer at the city's Environment Department | N/A |
| IoT Resource / Sensor / Object | NO₂ sensor on Egnatia Street, exposed as a web service | `https://no2-egnatia.iot.thessaloniki.gr/value` |
| Resource (the actual "thing") | The measured value, e.g. `41.7 µg/m³` | N/A |
| Application client / Smart City Webclient | **AirWatch**, an air-quality dashboard built by a vendor | `https://airwatch-thess.eu` (`targetdomain.com` in the figures) |
| SSO-Client / SSO-Webclient | The city's central login website (login form, iframe page, admin UI) | `https://sso.thessaloniki.gr` (`sso.sso-domain.com` in the figures) |
| SSO-Service | Central login and decision backend (REST API) | `https://api.sso.thessaloniki.gr` |
| Database | Users, attributes, policies | internal |

A second app, **WaterWise** (`https://waterwise-thess.com`, park irrigation), uses the same SSO.
That is the point of SSO: one login at `sso.thessaloniki.gr`, trusted by both apps.

<br>

# 1. Terminology

| Group | Names used | Same thing? |
|---|---|---|
| **The person** | Subject, User, end-user | Yes: the human. |
| **The app** | Application client, Web-client, Smart City Webclient, `targetdomain.com` | Yes: AirWatch in the browser. |
| **The thing wanted** | Object, Resource, IoT Resource, Sensor | Practically yes. Strictly, the sensor service is the IoT Resource and its measured value is the resource. |
| **What is done** | Action, operation | Yes, e.g. `read`, `write`. |
| **Central login website** | SSO-Client, SSO-Webclient, `sso.sso-domain.com` | Yes. Also hosts the iframe and admin UI. |
| **Central backend** | SSO-Service | Holds 3 endpoints: authentication, authorization, administration. |
| **The judge** | PDP, authorization endpoint | Yes, same component. |
| **The gate** | PEP | Lives inside each sensor. |
| **The login proof** | ID-token, authentication token, JWT | Yes. |

> **Is subject = Smart City client?**
> Not exactly.
> The subject is *who* acts (the user); the client is the *tool* used.
> The client carries the user's ID-token, like a lawyer carrying a signed power of attorney.
> A machine (e.g. a backend script with its own token) can also be a subject.

# 2 Core concepts

## 2a. Zero Trust (ZT)

"Never trust, always verify": every request is checked, wherever it comes from.

> **Castle vs. airport:** the perimeter model is a castle.
> Once over the bridge (inside the city's network/VPN), you roam freely.
> Zero Trust is an airport: boarding pass checked at check-in, the gate and the airplane.
> Being "inside" earns nothing.

## 2b. Authentication vs. Authorization

| | Question | Example | Where |
|---|---|---|---|
| **Authentication** | *Who are you?* | Username + password | Authentication endpoint |
| **Authorization** | *May you do this?* | May the user *read* the Egnatia sensor? | Authorization endpoint (PDP) |

> **Hotel:** showing your passport at reception is authentication.
> Which doors your key card opens is authorization.

## 2c. Single Sign-On (SSO)

Log in once at the SSO `https://sso.thessaloniki.gr`.
Use many independent apps.

> Like a university account that opens email, e-class and the library.


## 2d. Redirect and query parameter

A **redirect** sends the browser to another address.
A **query parameter** is extra info after `?`:

```
https://sso.thessaloniki.gr/?host=https://airwatch-thess.eu
```

> The `host=` part is a "return to sender" sticky note.

## 2e. Cookie (client-side)

Small data the browser stores *per domain*.
The ID-token is stored as a cookie of `sso.thessaloniki.gr`, which is exposed to theft through **XSS**.

## 2f. iframe

A "page inside a page": a component in **AirWatch** that loads content from `sso.thessaloniki.gr`.
Code inside it belongs to the SSO domain, so it **can** read the SSO cookie.

> **An embassy:** SSO territory inside AirWatch's country.
> AirWatch cannot enter, but can pass letters through the window.

## 2g. postMessage (post-messaging)

The browser's way for a page and a cross-domain iframe to exchange messages: the "letters through the window".

| Message | Meaning | Example |
|---|---|---|
| `maintain` | "Give me the token, renewed if possible." | `{ "type": "maintain" }` → `{ "token": "eyJhbGciOi..." }` |
| `logout` | "Delete all login info from the browser." | `{ "type": "logout" }` |

Gap: the iframe answers **anyone**, so `https://free-games.xyz` could embed it and steal the token.
Fix: check `event.origin` and answer only registered domains.

## 2h. ID-token / JWT (JSON Web Token)

Signed proof that the user logged in, made of three Base64 parts:
`header`, `payload` and `signature`:

```json
// Header
{
  "alg": "RS256",
  "typ": "JWT" 
}

// Payload
{
  "sub": "user-1042",         // Subject
  "username": "tboufikos",
  "iat": 1763640000,          // Issued at: 2025-11-20 12:00 UTC
  "exp": 1763643600           // Expires:   2025-11-20 13:00 UTC
}

// Signature: made with the SSO-Service's PRIVATE key
```

The token carries *who/subject* (`sub`).
Attributes like `department` and `security_level` are loaded from the database at decision time.

> **Festival wristband:** sealed, with ID and "valid until Sunday" printed on it.
> Whoever wears it gets in, thieves included.

## 2i. Asymmetric signing (private key / public key)

JWT tokens are **signed** with the PRIVATE key of SSO-Service.
The **public key** is published at the authentication endpoint and lets anyone **verify** them.

> **The king's signet ring:** only the king can make the wax seal.
> Everyone can recognise it.
> Any altered word breaks it.

## 2j. Stateless token and expiration

The server/SSO-Service keeps **no list** of issued tokens.
It trusts the token's own signed `exp`.

> A bus ticket with the expiry printed on it: the inspector just reads it, but headquarters cannot cancel a ticket already in someone's pocket.

## 2k. Extend-on-use refresh

An expired token can be renewed **within a grace window**.
Example: expiry 13:00 with a 30-min.
`maintain` at 13:10 succeeds, but it fails at 13:45 (log in again).

> A gym membership with a two-week grace period for renewal.

## 2l. Attributes and ABAC (Attribute-Based Access Control)

Access is decided by checking *characteristics* (attributes) against rules:

| Collection | Describes | Example values |
|---|---|---|
| `subject` | Who | `department: "environment"`, `secLevel: 4` |
| `object` | What | `type: "smartcity_measures"`, `secLevel: 3` |
| `action` | How | `type: "read"` |
| `environment` / dynamic | Request context | `ip: "195.251.12.40"`, `time: "13:15"` |

**Static** attributes rarely change (department), but the **dynamic** ones change per request (IP, time).

> **RBAC vs ABAC:** RBAC says "all doctors open the medicine cabinet".
> ABAC says "a doctor, on shift, on this ward, with enough clearance".

## 2m. Policy and rule

A **rule** is one true/false check (`#collection_attribute`).
A **policy** is a list of rules joined by **AND**.
Access is granted if **any one policy** is fully true.

```text
Policy "env-staff-read-measures":
  #subject_department == "environment"
  #subject_secLevel   >= #object_secLevel
  #object_type        == "smartcity_measures"
  #action_type        == "read"
```

> Pitfall: a policy with only `#subject_department == "environment"` would let the whole department do *anything*, overriding stricter policies.
> Policies with very few rules inside them are easier to be true, and accidentally grant access to users that should not have access to the resources.

## 2n. PEP and PDP

| | Meaning | Role | Lives where | Analogy |
|---|---|---|---|---|
| **PEP** | Policy Enforcement Point | Stops the request, gathers facts and attributes, enforces the answer | Inside each IoT sensor | The **bouncer** |
| **PDP** | Policy Decision Point | Evaluates attributes vs policies, decides if the requester is authorized | SSO-Service authorization endpoint | The **manager** the bouncer phones |

## 2o. SSO-Service endpoints

1. **Authentication endpoint**: checks passwords, issues signed JWTs, publishes the public key (*passport office*).
2. **Authorization endpoint**: the PDP (*judge*).
3. **Administration endpoint**: manages users, attributes, policies (*registry clerk*).

<br>

# 3. Figure 3: Authentication Flow (getting the ID-token)

Goal: the user opens **AirWatch**, logs in at the SSO, and **AirWatch** ends up holding the ID-token.

## 3.1 Diagram

```mermaid
sequenceDiagram
    autonumber
    actor U as Thomas (Subject, browser)
    participant SC as Smart City Webclient<br/>AirWatch<br/>airwatch-thess.eu
    participant SW as SSO-Webclient<br/>sso.thessaloniki.gr
    participant SS as SSO-Service<br/>api.sso.thessaloniki.gr
    participant DB as Database

    U->>SC: Opens AirWatch, clicks "Login"
    SC-->>SW: Browser redirect to sso.thessaloniki.gr/?host=https://airwatch-thess.eu
    U->>SW: Types username + password
    SW->>SS: Request ID-token with credentials
    SS->>DB: Look up user
    DB-->>SS: User record (password hash)
    SS-->>SW: Signed ID-token (or error)
    Note over SW: ID-token stored as cookie<br/>for sso.thessaloniki.gr
    SW-->>SC: Browser redirect back to https://airwatch-thess.eu
    Note over SC: AirWatch loads hidden iframe<br/>from sso.thessaloniki.gr
    SC->>SC: postMessage "token request" to iframe
    SC-->>SC: Iframe reads SSO cookie, replies with ID-token
    Note over SC: ID-token stored in AirWatch's cookie.<br/>User counts as authenticated.
```

(The `SC->>SC` arrows are AirWatch talking to the SSO iframe inside its own page.)

## 3.2 Steps

1. **Thomas, on the Smart City Webclient at `https://airwatch-thess.eu`**, clicks "Login".
AirWatch redirects the browser to `https://sso.thessaloniki.gr/?host=https://airwatch-thess.eu`.

2. **The SSO-Webclient at `https://sso.thessaloniki.gr`** shows the city login page. The user types credentials.

3. **The SSO-Webclient** sends them to the **SSO-Service authentication endpoint**: `POST https://api.sso.thessaloniki.gr/auth`.

4. **The SSO-Service** checks them against the **Database**.
If correct, it signs a JWT (`sub: "u-1042"`, `exp: 13:00`) with its private key. Otherwise, it returns `401 { "error": "invalid credentials" }`.

5. **The SSO-Service** returns the ID-token to the SSO-Webclient.

6. **The SSO-Webclient** stores it as a cookie of `sso.thessaloniki.gr`. AirWatch cannot read it yet.

7. **The SSO-Webclient** redirects back to the `?host` address, or to its admin UI if `?host` is missing.

8. **AirWatch** loads the hidden iframe from `sso.thessaloniki.gr` and sends it a "token request" via postMessage.

9. **The iframe**, belonging to the SSO domain, reads the SSO cookie and replies to **AirWatch** with the ID-Token `eyJhbGciOi...`.

10. **AirWatch** stores the ID-token in its own cookie. The user is authenticated and can request sensor values.

*Notes:*

* **No verification here:** AirWatch just holds the token. It is verified at authorization.
* **The "single" in SSO:** WaterWise's iframe can later read the same SSO cookie, so no second password prompt.

<br>

# 4. Figure 4: Token Refresh Flow (expired token, renewal via iframe)

Goal: renew an expired ID-Token silently, without a new password prompt.

Timeline: JWT was issued at 12:00, expires 13:00 with a 30-min grace period. Now **13:10**.

## 4.1 Diagram

```mermaid
sequenceDiagram
    autonumber
    participant SS as SSO-Service<br/>api.sso.thessaloniki.gr
    participant SC as Smart City Webclient<br/>AirWatch (+ hidden SSO iframe)
    participant SE as Sensor (IoT Resource + PEP)<br/>no2-egnatia.iot.thessaloniki.gr

    SC->>SE: Request sensor value using the EXPIRED ID-token
    SE->>SS: Authorization request: object/action attributes + ID-token
    Note over SS: Recognises the expired ID-token<br/>(signature OK, exp passed, renewable)
    SS-->>SE: ID-token is expired
    SE-->>SC: ID-token expiration message
    Note over SC: Client calls the iframe's "maintain"
    SC->>SS: IFRAME: maintaining ID-token (old token)
    SS-->>SC: IFRAME: new ID-token (or error)
    SC->>SE: Request sensor value using NEW ID-token
```

## 4.2 Steps

1. **AirWatch** requests the value with the **old ID-token**:
`GET https://no2-egnatia.iot.thessaloniki.gr/value`, header `Authorization: Bearer eyJ...(exp 13:00)`.
The client only learns about expiry when told.

2. **The Sensor's PEP** forwards to the **SSO-Service authorization endpoint**:
`{ object: { type: "smartcity_measures", secLevel: 3 }, action: { type: "read" }, token: "eyJ..." }`.

3. **The SSO-Service** finds a genuine signature but `exp` in the past. 13:10 is inside the grace time window, so "expired but renewable".
Policies are not evaluated.

4. **The SSO-Service** answers the sensor: "ID-token expired".

5. **The Sensor** returns `401 { "error": "id_token_expired" }` to **AirWatch.**

6. **AirWatch** sends `{ "type": "maintain" }` to the hidden **SSO iframe**.

7. **The SSO iframe** sends a maintain request with the old ID-token to the **SSO-Service**.

8. **The SSO-Service** issues a fresh token (`iat: 13:10`, `exp: 14:10`), or an error if past the window (e.g. 13:45).

9. **The iframe** passes the new ID-token (or error) to **AirWatch**. On error, full login again (Figure 3).

10. **AirWatch** retries with the new token and Figure 5 continues.

> JWT tokens are stateless, so a thief holding a stolen ID-token can also renew it within the time window.

<br>

# 5. Figure 5: Authorization Flow

Goal: decide with ABAC whether the user may *read* the Egnatia NO₂ sensor.

## 5.1 Diagram

```mermaid
sequenceDiagram
    autonumber
    participant SS as SSO-Service (PDP)<br/>api.sso.thessaloniki.gr
    participant DB as Database
    participant SC as Smart City Webclient<br/>AirWatch
    participant SE as Sensor (IoT Resource + PEP)<br/>no2-egnatia.iot.thessaloniki.gr

    SC->>SE: Request sensor value using the ID-token
    SE->>SS: Authorization request: object/actions attributes + <br/>ID-token + dynamic request data
    SS->>DB: Fetch subject attributes based on the ID-token
    DB-->>SS: Send the subject attributes + all the policies
    Note over SS: Validate ID-token and<br/>evaluate policies
    SS-->>SE: Authorized / not authorized / token invalid / token expired
    SE-->>SC: Requested value / error
    Note over SC: Draw chart, refresh token, or show "access denied"
```

## 5.2 Steps

1. **AirWatch** requests the value: `GET .../value` from the IoT sensor with `Authorization: Bearer eyJ...(valid until 14:10)`.

2. **The IoT sensor's PEP** builds the authorization request with its own attributes, the action, the ID-token of the requester, and dynamic data:

```json
{
  "token":   "eyJhbGciOiJSUzI1NiJ9.eyJzdWIiOiJ1LTEwNDIi...",                 # The JWT defines subject attrs
  "object":  { "type": "smartcity_measures", "secLevel": 3 },                # Object attrs
  "action":  { "type": "read" },                                             # Action attrs
  "request": { "ip": "195.251.12.40", "time": "2025-11-20T13:15:00Z" }       # Dynamic attrs
}
```

3. **The SSO-Service (PDP)** validates the ID-token. If invalid or expired, it stops here.

4. **The SSO-Service** loads the subject attributes from the **Database** entry of ID-token via `sub: "u-1042"`:
`{ "department": "environment", "secLevel": 4 }`.

5. **The SSO-Service** evaluates the policies:

| Rule | Filled in | Result |
|---|---|---|
| `#subject_department == "environment"` | `"environment" == "environment"` | ✅ |
| `#subject_secLevel >= #object_secLevel` | `4 >= 3` | ✅ |
| `#object_type == "smartcity_measures"` | Equal | ✅ |
| `#action_type == "read"` | `"read" == "read"` | ✅ |
| **Policy (AND)** | N/A | **✅ grant  access** |

6. **The SSO-Service** answers the sensor: `{ "authorized": true }`.

7. **The Sensor** returns `{ "value": 41.7, "unit": "µg/m³", "timestamp": "2025-11-20T13:15:00Z" }`.

8. **AirWatch** plots it on the time-series chart.

## The same flow, denied

A `transport`-department user with `secLevel: 2` fails rules 1 and 2 (`2 < 3`), and suppose that no other policy matches as well.
The sensor returns `403 { "error": "access denied" }`.

## The same flow, wrong action

The user tries `POST /config` (`action.type: "write"`).
Rule 4 fails, so access is denied in this case too.
This is **least privilege**: reading does not imply reconfiguring.

*Notes:*

* **Every request repeats this flow:** the sensor never "remembers" earlier approvals.
* **Roles:** the sensor (PEP) enforces, the SSO-Service (PDP) decides, the Database remembers, the client carries the token.
