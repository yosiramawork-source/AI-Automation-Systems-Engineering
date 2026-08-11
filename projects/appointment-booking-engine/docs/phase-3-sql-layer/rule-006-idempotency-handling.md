# 📂 Appointment Booking Engine

## 🔹 Rule 006: Idempotency Handling

**Status:** Completed

**Type:** Reliability

### Overview

Implemented the idempotency layer for duplicate request handling. The capability is divided into request claiming and request completion, allowing incoming requests to be reserved before workflow execution and completed with a cached response after processing.

### Technical Changes

- **Request claiming**
  - Added a function to validate and reserve an incoming request using `tenant_id`, `idempotency_key`, and `request_hash`.

- **Duplicate detection**
  - Detects existing requests that are currently processing or have already completed and prevents the same request from being processed again.

- **Placeholder records**
  - Creates a request placeholder before business processing to reserve the idempotency key.

- **Request hash validation**
  - Compares the incoming request hash with the stored hash to prevent an existing idempotency key from being reused for different request content.

- **Request completion**
  - Added a separate function to store the final workflow response and complete the idempotency record after processing.

- **Cached response reuse**
  - Stores the completed response so repeated requests can return the previous result without executing the booking workflow again.

- **Expiration handling**
  - Removes expired idempotency records before processing new requests.

### Validation

- New requests were allowed to continue after a placeholder record was created.
- Duplicate requests detected while processing were rejected.
- Completed duplicate requests returned the previously stored response.
- Reusing an idempotency key with a different request hash was rejected.
- Expired idempotency records were removed during request processing.

### Current Capabilities

- Reserve incoming requests before business workflow execution.
- Detect duplicate requests during processing.
- Reuse cached responses for completed duplicate requests.
- Reject idempotency keys reused with different request content.
- Manage expiration of stored request records.
- Separate request claiming from request completion.

### Next Step

- Implement Rule 007 for the next business logic or reliability capability of the Booking Engine.
