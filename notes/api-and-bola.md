# APIs & BOLA / IDOR

## What an API Is
A fixed service running on a server that handles requests and sends back responses acting as a controlled front door rather than exposing the raw database directly.

## Why Attackers Target APIs First
- APIs are exposed to the public internet so apps and clients can connect, while core servers and databases sit deeper inside behind tighter boundaries.
- Authorization logic lives at the API layer, making missing permission checks a direct target.

## BOLA / IDOR (Broken Object Level Authorization)
- **How it happens:** The API checks that a user is logged in, but fails to check whether that user actually owns or is permitted to access the requested record ID (for example, changing an ID in a request).
- **Why it matters:** A single record can reveal clues or patterns, and the same missing check across endpoints or automated requests at scale can expose broader data.

## Defender View
- Enforce object level ownership/permission checks on every request server side.
- Monitor for unusual ID enumeration, rapid sequential requests, or unexpected data access patterns.
