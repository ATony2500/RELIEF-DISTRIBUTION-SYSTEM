NATIONAL RELIEF DISTRIBUTION SYSTEM (NRDS)
Chapter 4 & 5 — Flowcharts and Algorithms
Author: ADACHE, Dominion Enemona (FT22ACMP0514)
Nasarawa State University, Keffi

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


1. USER LOGIN
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Flowchart:

```mermaid
flowchart TD
    A([User visits /login]) --> B{Already logged in?}
    B -- Yes --> C[/Dashboard/]
    B -- No --> D[/Show Login Form/]
    D --> E[User submits username and password]
    E --> F{Rate limit exceeded?\n10 attempts per minute}
    F -- Yes --> G[/429 Too Many Requests/]
    F -- No --> H[Lookup user by username]
    H --> I{User found?}
    I -- No --> J[/Error: Invalid credentials/]
    I -- Yes --> K{Account active?}
    K -- No --> L[/Error: Account deactivated/]
    K -- Yes --> M{Password correct?}
    M -- No --> J
    M -- Yes --> N[Set last_login timestamp]
    N --> O[Write LOGIN audit entry]
    O --> P[Create session]
    P --> C
```

Algorithm:

    INPUT:  username, password
    OUTPUT: session created or error message

    1. If user already authenticated, redirect to dashboard
    2. On POST: fetch user by username
    3. If not found or password wrong, return error
    4. If account inactive, return deactivated message
    5. Set last_login to current UTC time
    6. Write audit log entry
    7. Create login session and redirect


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


2. BENEFICIARY REGISTRATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Flowchart:

```mermaid
flowchart TD
    A([Open /beneficiaries/register]) --> B{Role: admin, coord,\nor field officer?}
    B -- No --> C[/403 Forbidden/]
    B -- Yes --> D[/Show Registration Form/]
    D --> E[Submit form]
    E --> F{NIN is 11 numeric digits?}
    F -- No --> G[/Error: Invalid NIN format/]
    F -- Yes --> H[Hash NIN with SHA-256]
    H --> I{Hash already exists?}
    I -- Yes --> J[/Error: Already registered/]
    I -- No --> K{Names and LGA provided?}
    K -- No --> L[/Error: Required fields missing/]
    K -- Yes --> M[Call NIN verifier]
    M --> N{Head of household?}
    N -- Yes --> O[Create household record]
    O --> P[Create Beneficiary record]
    N -- No --> P
    P --> Q[Store NIN as SHA-256 hash]
    Q --> R[Write audit entry]
    R --> S[/Redirect to Beneficiary profile/]
```

Algorithm:

    INPUT:  nin, first_name, last_name, lga_id, vulnerability flags
    OUTPUT: new Beneficiary record or validation error

    1. Validate NIN is exactly 11 numeric digits
    2. Compute SHA-256(nin); check for existing match in database
       - If match found, reject as duplicate
    3. Validate required fields: first_name, last_name, lga_id
    4. Call NIN verifier (simulated NIMC API)
    5. If registrant is head of household, create household record first
    6. Create Beneficiary: store nin_hash and masked NIN (e.g. 123****901)
    7. Commit and write CREATE_BENEFICIARY audit entry


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


3. INVENTORY MANAGEMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Flowchart:

```mermaid
flowchart TD
    A([Stock Movement Request]) --> B[Fetch item from database]
    B --> C{movement_type?}
    C -- receipt / transfer_in / adjustment --> D[quantity = quantity + amount]
    C -- dispatch / transfer_out / loss --> E{Stock sufficient?}
    E -- No --> F[/Error: Insufficient stock/]
    E -- Yes --> G[quantity = quantity - amount]
    D & G --> H[Insert StockMovement record]
    H --> I[Write STOCK_MOVEMENT audit entry]
    I --> J[/Show updated balance/]
```

Algorithm:

    INPUT:  item_id, movement_type, quantity
    OUTPUT: updated stock level, new movement record

    INBOUND types  : receipt, transfer_in, adjustment
        quantity_available += quantity

    OUTBOUND types : dispatch, transfer_out, loss
        IF quantity_available < quantity THEN
            RETURN error "Insufficient stock"
        quantity_available -= quantity

    INSERT StockMovement record
    COMMIT and write audit entry


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


4. DISTRIBUTION RECORDING (TWO-STEP)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Flowchart:

```mermaid
flowchart TD
    A([Open distribution form]) --> B[Step 1: Fill form\nbeneficiary, item, qty, point]
    B --> C{All fields valid\nand stock sufficient?}
    C -- No --> D[/Show validation error/]
    C -- Yes --> E[/Show confirmation preview/]
    E --> F[Step 2: User confirms]
    F --> G{Duplicate record?\nbatch + beneficiary + item}
    G -- Yes --> H[/Flash: Already distributed/]
    G -- No --> I[Lock item row\nSELECT FOR UPDATE]
    I --> J{Stock still\nsufficient?}
    J -- No --> K[/Error: Insufficient stock/]
    J -- Yes --> L[Insert DistributionRecord]
    L --> M[Deduct stock quantity]
    M --> N[Insert dispatch StockMovement]
    N --> O[Write RECORD_DISTRIBUTION audit]
    O --> P[/Flash: Recorded successfully/]
```

Algorithm:

    STEP 1 — Validation
        Verify beneficiary, item, quantity > 0, distribution point
        Check item.quantity_available >= quantity_given
        If valid, show confirmation preview

    STEP 2 — Commit
        Check for duplicate: batch_id + beneficiary_id + item_id
            If exists, reject with warning

        BEGIN TRANSACTION
            Lock item row (SELECT FOR UPDATE)
            Re-check stock availability
            INSERT DistributionRecord (status = completed)
            item.quantity_available -= quantity_given
            INSERT StockMovement (type = dispatch)
        COMMIT
        Write audit entry


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


5. ROUTE OPTIMISATION — NEAREST NEIGHBOUR
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Flowchart:

```mermaid
flowchart TD
    A([Open route optimisation page]) --> B[Select distribution points]
    B --> C{Points selected\nand warehouse has GPS?}
    C -- No --> D[/Show error/]
    C -- Yes --> E[Set current position = warehouse origin]
    E --> F{Unvisited points remain?}
    F -- Yes --> G[Compute Haversine distance\nto every unvisited point]
    G --> H[Select nearest point]
    H --> I[Add to ordered stops\nAccumulate total distance]
    I --> J[Move current position to chosen point]
    J --> F
    F -- No --> K[Save DeliveryRoute record]
    K --> L[Save RouteStop records\nin order with distances]
    L --> M[Link route to batch]
    M --> N[Write OPTIMISE_ROUTE audit]
    N --> O[/Display ordered stops and total km/]
```

Haversine Distance Formula:

    INPUT:  lat1, lon1, lat2, lon2  (decimal degrees)
    OUTPUT: distance in kilometres

    R    = 6371.0
    phi1 = radians(lat1)
    phi2 = radians(lat2)
    a    = sin((phi2-phi1)/2)^2 + cos(phi1) * cos(phi2) * sin((lon2-lon1)/2)^2
    c    = 2 * atan2(sqrt(a), sqrt(1-a))
    dist = R * c

Nearest Neighbour Algorithm:

    INPUT:  origin (lat, lon), points [(id, lat, lon), ...]
    OUTPUT: ordered_stops, total_km
    COMPLEXITY: O(n^2)

    unvisited    = copy of points
    current_pos  = origin
    ordered_stops = []
    total_km     = 0

    WHILE unvisited is not empty:
        best_dist = INFINITY
        FOR each point in unvisited:
            d = Haversine(current_pos, point)
            IF d < best_dist THEN
                best_dist = d
                best_point = point
        Remove best_point from unvisited
        Append (best_point, best_dist) to ordered_stops
        total_km += best_dist
        current_pos = best_point

    RETURN ordered_stops, total_km

    Note: open-path variant — route ends at last stop,
    does not return to warehouse origin.


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


6. AUDIT TRAIL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Algorithm (applied to every create, update, and delete action):

    INPUT:  action, entity_type, entity_id, description
    OUTPUT: AuditLog record persisted with the same transaction

    TRY:
        INSERT AuditLog (
            user_id     = current_user.id,
            ip_address  = request.remote_addr,
            action      = action,
            entity_type = entity_type,
            entity_id   = entity_id,
            description = description,
            timestamp   = now(UTC)
        )
        db.commit()

    EXCEPT any error:
        db.rollback()
        raise exception    // failure rolls back the whole operation


━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━


ALGORITHM COMPLEXITY SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

    Algorithm                        Complexity    Source file
    ─────────────────────────────────────────────────────────────
    NIN SHA-256 hashing              O(1)          models/beneficiary.py
    Duplicate NIN detection          O(1)          models/beneficiary.py
    RBAC permission check            O(r)          utils/decorators.py
    Haversine distance               O(1)          utils/route_optimizer.py
    Nearest Neighbour route          O(n^2)        utils/route_optimizer.py
    Concurrent stock deduction       O(1)          routes/distribution.py
    Duplicate distribution guard     O(1)          routes/distribution.py
    Low-stock detection              O(n)          routes/inventory.py
    Audit log commit                 O(1)          utils/helpers.py
