# Decentralized ZT-IAM with DIDs, VCs and ReBAC: Explained with a Running Example

Paper: `Kyriakidou, Papathanasiou, Siris, Fotiou, Polyzos, Cánovas Martínez, Skarmeta, "Identity and Access Management for the Computing Continuum", MECC '25`.


## The running scenario: Thessaloniki Smart City and AUTh

| Role | Concrete example | Address (domain) |
|---|---|---|
| Organization (credential issuer) | Aristotle University of Thessaloniki (AUTh) | N/A |
| IdM | AUTh's identity management system (FLUIDOS IdM) | `https://idm.auth.gr` |
| User (holder) | Thomas, researcher at AUTh's CS department | DID `did:fluidos:auth:thomas` |
| Client application | **EnergyLab**, a research dashboard with Thomas's digital wallet | `https://energylab.auth.gr` |
| Asset owner | Thessaloniki municipality, which owns the meters and writes the policies | N/A |
| Protected resource | Smart plug 1 on a municipal building, exposed as a web service | `https://plug1.iot.thessaloniki.gr/energy` |
| Asset group | All energy meters of the municipal buildings | `buildings` group |
| PEP | Ory Oathkeeper in front of the plug | `https://gw.iot.thessaloniki.gr` |
| PDP, PAP, PIP | The city's access control services, with the PAP's relationships kept in OpenFGA | internal |

The key idea is **segregated trust**.
AUTh decides *who Thomas is* and his attributes (orgs manage their users).
The city decides *what AUTh researchers may do* with its meters (asset owner manage their policies).
Neither side can override the other.

> **Analogy:** your university signs a paper saying `Thomas is our researcher` in the context of a visit in another university's lab.
> The host lab keeps its own rulebook saying `Researchers from partner universities may read the meters`.
> The guard checks the paper's seal and the rulebook, and nobody calls your university for permission.

<br>

# 1. Key terms

| Term | Meaning | Example |
|---|---|---|
| **DID** | Decentralized Identifier: a URL-like ID that resolves to a DID document with public keys | `did:fluidos:auth:thomas` |
| **VC** | Verifiable Credential: attributes signed by the issuer, with expiry and revocation metadata | "Thomas, `cs_department`, `researcher`, valid until 2027-06-30", signed by AUTh |
| **VP** | Verifiable Presentation: one or more VCs wrapped and signed by the holder's DID key | Built fresh for every request |
| **Nonce** | Hash of the request's HTTP headers, a timestamp and a random 128-bit value | Makes each VP usable once |
| **ReBAC** | Relationship-Based Access Control, as in Google Zanzibar | Tuples `[subject, relation, object]` |
| **Contextual relationship** | A temporary tuple built from the VP for one decision and never stored | `[thomas, researcher, AUTh]` |

**Policy form:** "Users with attribute A issued by organization O have relation R with asset S".

```text
Stored policy (OpenFGA, written by the city):
  researcher@AUTh  -> reader -> buildings
  plug1            -> member -> buildings     (inheritance: reader of buildings = reader of plug1)
```

<br>

# 2. Figure 1: The full workflow

## 2.1 Diagram

```mermaid
sequenceDiagram
    autonumber
    participant ORG as Organization (AUTh)
    participant IDM as IdM<br/>idm.auth.gr
    actor U as Thomas + EnergyLab<br/>(wallet)
    participant PEP as PEP<br/>Ory Oathkeeper
    participant PDP as PDP
    participant PIP as PIP
    participant PAP as PAP + OpenFGA
    participant OWN as Owner (City)
    participant R as Smart plug 1

    Note over ORG,U: Setup and enrollment (before step 1)
    ORG->>IDM: Registers, sends metadata + keys, gets a DID
    U->>IDM: Enrolls, sends public key, gets a DID
    ORG->>IDM: Binds attributes to Thomas's DID
    OWN->>PAP: Defines ReBAC model and tuples

    IDM-->>U: Step 1: Signed VC (attributes, expiry, revocation info)
    Note over U: VC kept in the wallet and reused

    U->>PEP: Step 2: GET /energy + fresh VP (nonce) in the HTTP auth header
    PEP->>PDP: Step 3: Forward request for evaluation
    PDP->>PIP: Step 4: Validate the VP
    PIP->>IDM: Check issuer, resolve DID document, check revocation
    IDM-->>PIP: DID document + revocation status
    PIP-->>PDP: Verified attributes (or failure)
    Note over PDP: Builds contextual relationship<br/>[thomas, researcher, AUTh]
    PDP->>PAP: Step 4: "Does thomas have reader with plug1?"
    PAP-->>PDP: true / false
    PDP-->>PEP: Step 5: Permit / Deny
    PEP->>R: Step 6: Forward request (only if permitted)
    R-->>U: Energy reading, or 403 from the PEP
```

## 2.2 Steps

0. **Setup and enrollment:** AUTh and Thomas register with AUTh's IdM, send metadata and key material, and each get a DID.
AUTh binds Thomas's attributes (`cs_department`, `researcher`) to his DID.
Separately, the city (owner) writes its ReBAC model and tuples into the PAP.

1. **VC issuance (step 1):** Thomas requests a VC from the IdM.
The VC contains his DID, his attributes, an expiration timestamp and revocation metadata, and is signed by AUTh.
It is stored in his wallet and reused for many requests, so the IdM is not contacted on every access.

2. **Authorization request (step 2):** EnergyLab builds a **fresh VP** from the VC for this one request.
The VP includes a nonce made by hashing the request's HTTP headers, the current timestamp and a random 128-bit number.
Thomas's DID private key signs the VP, which is placed in the HTTP authentication header:
`GET https://plug1.iot.thessaloniki.gr/energy`.

3. **Forward to the PDP (step 3):** the PEP (Ory Oathkeeper) intercepts the request and forwards it to the PDP.
The PEP decides nothing itself.

4. **Credential validation (step 4, PDP to PIP):** the PDP extracts the VP and sends it to the PIP, which works with the IdM:
    1. It checks that the VC inside was signed by a **trusted organization** (AUTh).
    2. It resolves Thomas's **DID document** and checks the VC's **revocation status**.
    3. It takes Thomas's public key from the DID document and verifies the **VP signature**.
    4. If everything passes, it returns Thomas's attributes to the PDP.

5. **Policy evaluation (step 4, PDP to PAP):** the PDP turns the attributes into a **contextual relationship**: `[thomas, researcher, AUTh]`.
It exists only for this decision and is not stored.
The PDP then asks the PAP (OpenFGA): "Does thomas have `reader` with `plug1`?"

| Check | Filled in | Result |
|---|---|---|
| VC issuer trusted, VC not revoked or expired | AUTh, valid | ✅ |
| VP signature and nonce | Matches Thomas's DID key and this request | ✅ |
| `researcher@AUTh` → `reader` → `buildings` | Stored policy | ✅ |
| `plug1` → `member` → `buildings` | Inheritance | ✅ |
| **Decision** | N/A | **✅ permit** |

6. **Decision back to the PEP (step 5):** the PDP returns permit or deny.
The text calls this step 6, but Figure 1 labels the PDP to PEP arrow as 5.

7. **Enforcement (step 6):** on permit, the PEP forwards the request to smart plug 1 and Thomas gets the reading.
On deny, the PEP rejects the request and the plug never sees it.

## The same flow, denied

Thomas leaves AUTh, and the IdM **revokes** his VC.
His wallet still holds a VC that has not expired, but at step 4 the PIP finds it revoked, so the request is denied.
The city did not change anything: revocation by the issuer is enough.

## The same flow, replayed

An attacker captures Thomas's request and resends the VP.
The nonce is bound to the original headers and timestamp, so the check at step 4 fails.
The attacker also cannot build a new VP without Thomas's DID private key, which is why **token sharing** does not work either.

*Notes:*

* **Every request repeats steps 2 to 6:** there is no session and no reusable token, which is the paper's "continuous authentication and authorization".
* **Long VC, short VP:** the VC lives for months in the wallet, but each VP is used for one request.
* **Adding a device:** the city adds one tuple (`plug2 → member → buildings`), and all AUTh researchers can read it without a policy change.
* **Open trade-off:** caching DID documents and revocation status in the PIP would speed up decisions, but a revoked VC would keep working until the cache expires.
