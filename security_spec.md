# Security Spec for NEGOCIMO Firebase

## Data Invariants:
1. Products can only be created, updated, or deleted by authenticated administrators. Anyone can read active products.
2. Settings can only be updated by authenticated administrators. Anyone can read settings.
3. Messages (leads) can be created by anyone (unauthenticated users), but can only be read, updated, or deleted by administrators.
4. Admins can only be managed by administrators.

## The "Dirty Dozen" Payloads:
1. **Unauthenticated Product Creation**: Attempting to create a product without being logged in. (Expected: DENIED)
2. **Non-Admin Product Update**: A logged-in user who is not an admin attempting to update a product price. (Expected: DENIED)
3. **Invalid Product Payload**: An admin attempting to create a product with missing required fields (e.g., `name` missing). (Expected: DENIED)
4. **Product Size Exhaustion Attack**: An admin attempting to create a product with a `name` exceeding 200 characters. (Expected: DENIED)
5. **Ghost Field in Product**: An admin creating a product with an extra field not in the schema (e.g., `isPromoted`). (Expected: DENIED)
6. **Public Message Read**: An unauthenticated user attempting to list or read `messages`. (Expected: DENIED)
7. **Message Payload Injection**: An unauthenticated user sending a message with a string > 5000 chars in `message` field. (Expected: DENIED)
8. **Invalid Message Status Update**: An unauthenticated user attempting to update the status of a message. (Expected: DENIED)
9. **Unauthenticated Settings Read**: An unauthenticated user attempting to read settings. (Expected: ALLOWED)
10. **Unauthenticated Settings Update**: An unauthenticated user attempting to update settings. (Expected: DENIED)
11. **Admin Privilege Escalation**: A user attempting to add themselves to the `admins` collection. (Expected: DENIED, only admins can write to admins)
12. **Settings Ghost Field**: An admin attempting to add a non-schema field to `settings`. (Expected: DENIED)

## The Test Runner:
We will write a `firestore.rules.test.ts` to verify these invariants using `@firebase/rules-unit-testing`.
