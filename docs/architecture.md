# Architecture

The system uses three layers so each part can change independently.

## 1. Presentation layer

What users see and touch. It provides separate dashboards for each role and adapts to desktop, tablet, and phone.

- **Patient:** profile, profile updates, and a list of pending access requests to approve or deny.
- **Doctor:** profile, profile updates, and a patient list with the ability to request access.
- **Nurse:** patient enrollment form with validation.
- **Admin:** account management.

## 2. Application layer

The logic between the screens and the stored data.

- Handles requests and routes them by role.
- Checks credentials and role permissions on every call.
- Applies encryption and decryption rules.
- Writes an audit entry for every sensitive action.

## 3. Data layer

Stores users, records, access requests, and logs. Sensitive fields are stored in encrypted form.

## Data flow

```
User -> Presentation -> Application -> Data
                          |-- check role
                          |-- check patient consent
                          |-- encrypt / decrypt
                          |-- write audit log
```


## Access request lifecycle

`Requested -> Pending patient review -> Approved or Denied -> (Approved) record visible -> Logged`

