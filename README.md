# tsv-auth

Session and bearer authentication for TSX-VM. Use a core build with `signJwtData` and `verifyJwtData`. Pin the algorithm, verification key and audience in application configuration, not in request parameters. Password hashing and verification delegate to core Argon2id.

```ts
import { SessionService, MemorySessionStore, bearer, guard } from "./index"

const sessions = new SessionService(new MemorySessionStore())
const authenticate = bearer(async (token: string) => await sessions.verify(token))
const authorize = guard((subject: string) => subject === "operator")
```

Register authentication before authorization. Create a session **after** checking credentials; pass the bearer token only over HTTPS. `create(subject, ttlMs)` returns the token once; call `revoke(token)` at logout. The memory store is process-local. For shared sessions inject a TDBC connection (call `init()` first) or the Redis adapter. Use JWT timestamps in seconds, not the session TTL unit of milliseconds.

Run `tsv test .` and `tsv build --lib index.tsv`. Use a toolchain with SQLite enabled to run the TDBC session test.
