# Tools Reference

Complete parameter schemas for all Nova MCP tools.

---

## Fleet Management

### `get_fleet_status`

List vehicles in the carrier's fleet.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `status` | `"free" \| "busy" \| "all"` | yes | Filter by vehicle availability status |
| `page` | `number` | no | Page number for pagination (default: 1, page size: 5) |

**Returns:** Paginated list of vehicles with plate, type, location, status, schedule, and coordinates.

---

### `get_vehicle_info`

Get detailed information about a specific vehicle.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `licensePlate` | `string` | yes | License plate or make of the vehicle (fuzzy matched) |

**Returns:** Vehicle details including exact location, status, busy-until time, and upcoming availability schedule.

---

### `search_fleet_location`

Find vehicles nearest to a location.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `locationName` | `string` | yes | City, region, or country to search near (e.g. "Antwerp, BE") |

**Returns:** Up to 3 closest vehicles with distance in km, status, and current location.

---

### `get_vehicle_matches`

Find the best available live shipments for a vehicle (or the whole fleet).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `licensePlate` | `string` | no | License plate to find matches for a specific vehicle. Omit for fleet-wide. |

**Returns:** Top 5 matches ranked by score, with origin, destination, loading time, price, rate per km (paid and effective), deadhead distance, and connecting load opportunities.

---

### `get_proposed_chains`

List pending freight chain proposals pushed by a TOVR dispatcher.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `licensePlate` | `string` | no | Filter proposals for a specific vehicle |

**Returns:** List of proposals with offer ID, chain name, deadhead distance, and vehicle plate.

---

### `check_shipments_vehicle_fit`

Check if specific shipments are feasible for a vehicle based on schedule and location.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `licensePlate` | `string` | yes | License plate of the vehicle |
| `shipmentIds` | `string[]` | yes | Array of shipment IDs to check |

**Returns:** Per-shipment feasibility analysis with deadhead distance, wait time, and compatibility score. Constraints: max 300 km deadhead, max 72 hours wait.

---

## Load Search

### `search_available_loads`

Search for available freight loads with complex filters.

**Location filters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `originLocation` | `string` | no | City, ZIP, or address of loading |
| `originCountryCode` | `string` | no | 2-letter ISO code (e.g. "DE", "BG") |
| `originRadiusKm` | `number` | no | Search radius around origin (default: 100 km) |
| `destLocation` | `string` | no | City, ZIP, or address of unloading |
| `destCountryCode` | `string` | no | 2-letter ISO code for destination country |
| `destRadiusKm` | `number` | no | Search radius around destination (default: 100 km) |

**Date filters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `loadingDateStart` | `string` | no | Start of loading window (YYYY-MM-DD) |
| `loadingDateEnd` | `string` | no | End of loading window (YYYY-MM-DD) |
| `unloadingDateStart` | `string` | no | Start of delivery window (YYYY-MM-DD) |
| `unloadingDateEnd` | `string` | no | End of delivery window (YYYY-MM-DD) |

**Price filters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `minPriceEur` | `number` | no | Minimum total price in EUR |
| `maxPriceEur` | `number` | no | Maximum total price in EUR |
| `pricePerKm` | `number` | no | Target EUR/km (switches to per-km mode) |
| `pricePerKmTolerance` | `number` | no | +/- tolerance around pricePerKm |
| `excludeEstimatedPrice` | `boolean` | no | Exclude loads with non-confirmed prices |

**Distance and platform filters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `minDistanceKm` | `number` | no | Minimum route distance |
| `maxDistanceKm` | `number` | no | Maximum route distance |
| `platforms` | `string[]` | no | Filter by platform (e.g. `["timocom", "transporeon", "cargoradar"]`) |

**Requirement filters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `requiresAdr` | `boolean` | no | Only ADR (hazmat) loads |
| `requiresEquipmentExchange` | `boolean` | no | Only loads requiring equipment exchange |
| `equipmentUid` | `string` | no | Specific equipment UID |
| `minRating` | `number` | no | Minimum shipper rating (1-5) |
| `hasWaypoints` | `boolean` | no | Filter for loads with intermediate stops |
| `shipperName` | `string` | no | Filter by shipper company name |

**Pagination and sorting:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sortField` | `"loading_date" \| "delivery_date" \| "route_segments" \| "costs"` | no | Sort field |
| `sortDirection` | `"asc" \| "desc"` | no | Sort direction (default: desc) |
| `page` | `number` | no | Page number (default: 1) |
| `pageSize` | `number` | no | Results per page (default: 5, max: 25) |

**Returns:** Paginated list of loads with origin, destination, loading time, shipper, platform, price, rate per km, and distance.

---

## Operations

### `report_vehicle_available`

Report a vehicle as empty/available at a specific location and time.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `licensePlate` | `string` | yes | License plate of the vehicle |
| `locationName` | `string` | yes | City or address where the vehicle will be available |
| `availableFrom` | `string` | yes | ISO 8601 datetime when the vehicle becomes available |

**Returns:** Confirmation with vehicle details, geocoded location, and formatted availability time.

---

### `request_direct_offer`

Retrieve shipper contact details and prepare a booking for a selected load.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `licensePlate` | `string` | yes | License plate of the vehicle taking the load |
| `shipmentId` | `string` | yes | ID of the shipment to request details for |

**Returns:** Full offer details including shipper contact (name, email, phone), loading/delivery times, addresses, price breakdown, rate per km, and a tracking URL.

---

### `confirm_win`

Confirm that the carrier secured a load on the external platform. Triggers commission invoicing.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `offerId` | `string` | yes | ID of the offer to confirm |

**Returns:** Invoice URL, PDF link, and invoice number. Checks for overdue invoices and billing details before proceeding.

---

## Context

### `list_my_companies`

List all companies the authenticated user belongs to. Takes no parameters.

**Returns:** Array of companies with name and VAT number.

---

### `set_company_context`

Switch the active company context for multi-company users.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `companyVat` | `string` | yes | VAT number of the company to switch to |

**Returns:** Confirmation with active company details.
