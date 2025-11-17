## 1. Features

- **Hierarchical storage model**
  - Represents physical storage as a typed node hierarchy: `Cabinet`, `Wardrobe`, `Shelf`, `Drawer`.
  - Models storage units as containers: `Box`, `Organizator`, `InPlace`, always attached to shelves or drawers.
  - Enforces valid parent–child relationships at the application layer via explicit type rules.

- **Container and item lifecycle management**
  - Supports creation, update, and deletion of containers.
  - Stores items exclusively inside containers.
  - Provides operations for moving containers between compatible parent nodes.
  - Provides operations for moving items between containers.

- **QR code generation and resolution**
  - Assigns each container a 8-character *identifier (ID)*.
  - Generates QR label images embedding the *container ID* and a rendered name.
  - Supports both file-based QR images (`qrcodes/<ID>.png`) and on-demand PNG responses (`/container/{id}/qr.png`).
  - Regenerates QR labels when container names are modified to keep labels in sync.

- **Extensible item metadata (type/field system)**
  - Defines item types with identifiers and unique names.
  - Attaches custom fields per type with supported kinds: `text`, `number`, `select`, `date`, `checkbox`.
  - Persists per-item field values using an EAV-style schema (`item_types`, `item_fields`, `item_field_values`).
  - Ensures uniqueness of machine field keys per type (via `slugify_label` and conflict resolution).
  - Maintains explicit field ordering for deterministic presentation in the UI.

- **Search and navigation capabilities**
  - Implements global search across container names/types, node names, item names, and item notes.
  - Returns search results grouped by container with matched items listed per container.
  - Exposes dedicated views for nodes (`/node/{id}`) and containers (`/container/{id}`) with contextual hierarchy information.

- **Data integrity**
  - Initializes and migrates the SQLite schema on startup (`init_db`).
  - Performs recursive deletion of nodes, descendant nodes, containers, items, and associated QR PNGs.
  - Computes and exposes item counts and container statistics for node-level summaries.

- **Local TLS and certificate handling**
  - Integrates with `mkcert` to locate the local Certificate Authority root (`_guess_mkcert_caroot`).
  - Exports only the mkcert root CA public certificate into `./certs` in multiple formats (`rootCA.pem`, `.crt`, `.cer`).
  - Serves certificate files via a static mount (`/certs`).
  - Uses configurable paths (`TLS_CERT_FILE`, `TLS_KEY_FILE`) for uvicorn TLS termination.

- **JSON endpoints for external integration**
  - Provides read-only JSON endpoints for containers, items, item types, and fields
  - Enables secondary tooling or automation to consume the same data model without HTML scraping

- **Single-host, self-contained deployment model**
  - Implemented as a single FastAPI application with SQLite as the only persistence layer
  - Does not depend on external databases or services, and is intended for deployment on a single host within a trusted local network


---

## 2. Architecture Overview

Home QR Inventory is implemented as a single-process FastAPI application with SQLite as the persistence layer. All application logic, including schema management, QR generation, hierarchical operations, and certificate handling, is contained within `app.py`. No external services or message brokers are required.

The application exposes both HTML views (via server-side templates) and JSON endpoints over HTTP, and serves static assets, QR images, and certificate files from the local filesystem.

### 2.1 Runtime components

At runtime, the system consists of the following main components:

- **FastAPI application**
  - Defines all HTTP routes (HTML and JSON).
  - Handles form submissions for node, container, and item operations.
  - Implements validation and type rules for the storage hierarchy.

- **Template rendering (Jinja2)**
  - Uses `Environment` with a `FileSystemLoader` bound to the `templates/` directory.
  - Renders HTML responses for map, node, container, type, and certificate installation views.
  - Encapsulated via a small `render()` helper that returns `HTMLResponse` objects.

- **Persistence (SQLite)**
  - Single database file: `data.sqlite3` in the project root.
  - Accessed via `sqlite3` with `Row` factory for dictionary-like access.
  - Schema creation and lightweight migration performed at startup by `init_db()`.
  - Data access encapsulated in small helpers (`get_db()`, `list_item_types()`, `fields_for_type()`, `values_for_items()`, etc.).

- **Static file serving**
  - `StaticFiles` mount for general static assets under `/static`.
  - `StaticFiles` mount for generated QR label images under `/qrcodes`.
  - `StaticFiles` mount for exported certificate artifacts under `/certs`.

- **QR code and image processing**
  - QR payloads are generated per container using `qr_payload_for_container()`.
  - QR code matrix generation handled by the `qrcode` library.
  - Image composition (QR + label text, padding, layout) handled by Pillow (`PIL`).
  - Both file-based generation (`save_qr_with_label`) and on-demand generation (`build_qr_with_label_bytes`) are implemented.

- **Certificate handling and TLS integration**
  - `_guess_mkcert_caroot()` attempts to resolve the mkcert CA root directory.
  - `export_mkcert_root_only()` copies only the mkcert root CA public certificate into `certs/`.
  - TLS certificate and key for uvicorn are referenced via `TLS_CERT_FILE` and `TLS_KEY_FILE`.
  - An installation helper view (`/install-certificate`) provides access to CA files exported under `/certs`.

### 2.2 Request handling flow

The typical request/response flow is:

1. **HTTP request received**
   - Incoming HTTP requests are terminated by uvicorn and dispatched to the FastAPI application.

2. **Routing and validation**
   - FastAPI route handlers (`@app.get`, `@app.post`) match the URL and HTTP method.
   - Path parameters, query parameters, and form data are parsed and validated using FastAPI’s type hints.

3. **Database interaction**
   - A SQLite connection is obtained via `get_db()`.
   - The handler executes one or more SQL statements (e.g. read containers, insert item, update node, etc.).
   - Connections are explicitly committed and closed when the operation completes.

4. **Business logic and hierarchy rules**
   - Application-layer rules enforce allowed node/container types and parent–child relationships.
   - Operations such as recursive deletion (`delete_node_recursive`), container move, and item move are executed with explicit checks.
   - Auxiliary computations (e.g. counts, per-type breakdowns, metadata joins) are performed before rendering.

5. **Response generation**
   - For HTML endpoints, the handler invokes `render(template, **context)` to produce an `HTMLResponse`.
   - For JSON endpoints, the handler returns `JSONResponse` with serialized data structures.
   - For QR image endpoints, the handler returns a binary `Response` with `image/png` content type and appropriate cache headers.

### 2.3 Deployment model

The application is intended to run as a single host process within a trusted local network:

- Typically started with `uvicorn app:app` (HTTP) or with additional `--ssl-certfile` / `--ssl-keyfile` parameters (HTTPS).
- No external database or cache is used; all state is persisted in `data.sqlite3` in the project directory.
- All QR codes and certificate files are stored and served from local directories (`qrcodes/`, `certs/`), and can be fully regenerated from the database and mkcert CA as needed.

### 2.4 Directory layout

At runtime, the project root typically contains:

```text
.
├── app.py               # Main FastAPI application
├── data.sqlite3         # SQLite database (auto-created on first run)
├── requirements.txt     # Python dependencies
├── templates/           # Jinja2 templates (HTML)
├── static/              # Static assets (CSS, JS, images)
├── qrcodes/             # Generated container QR label PNGs (served at /qrcodes)
├── certs/               # Exported mkcert root CA files (served at /certs)
├── cert.pem             # TLS certificate for uvicorn
└── key.pem              # TLS private key for uvicorn
```

## 3. Data Model

The application persists all state in a single SQLite database file: `data.sqlite3`.  
Schema creation and lightweight migration are performed by `init_db()` on startup.

---

### 3.1 Nodes

**Table:** `nodes`  

Represents the structural elements of the storage hierarchy.

| Column      | Type            | Description                                                       |
|-------------|-----------------|-------------------------------------------------------------------|
| `id`        | TEXT (PK)       | Unique identifier for the node                                    |
| `type`      | TEXT            | Node type: `Cabinet`, `Wardrobe`, `Shelf`, `Drawer`               |
| `name`      | TEXT            | Human-readable node name                                          |
| `parent_id` | TEXT (nullable) | References `nodes.id` of the parent node                          |
| `note`      | TEXT            | Optional free-form note                                           |

Allowed parent–child relationships are enforced at the application layer:

```python
ALLOWED_NODE_CHILDREN = {
    "ROOT": {"Cabinet", "Wardrobe"},
    "Cabinet": {"Shelf", "Drawer"},
    "Wardrobe": {"Shelf", "Drawer"},
    "Shelf": set(),
    "Drawer": set(),
}
```
---

### 3.2 Containers

**Table:** `containers`  
**Purpose:** Represents storage units that live under shelves or drawers.

#### 3.2.1 Columns

| Column       | Type        | Description                                              |
|-------------|-------------|----------------------------------------------------------|
| `id`        | `TEXT` (PK) | Unique identifier; 8-character hex derived from `uuid4` |
| `type`      | `TEXT`      | Container type: `Box`, `Organizator`, `InPlace`          |
| `name`      | `TEXT`      | Human-readable container name                            |
| `parent_id` | `TEXT`      | References `nodes.id` (must be a `Shelf` or `Drawer`)    |
| `note`      | `TEXT`      | Optional free-form note                                  |

#### 3.2.2 Allowed parent types

```python
ALLOWED_CONTAINER_BY_PARENT = {
    "Shelf": {"Box", "Organizator", "InPlace"},
    "Drawer": {"Box", "Organizator", "InPlace"},
}
```

#### 3.2.3 Derived resources

Each container has:

- A detail page: `/container/<id>`
- A QR label PNG: `qrcodes/<id>.png`

---

### 3.3 Items

**Table:** `items`  
**Purpose:** Represents concrete items stored inside containers.

#### 3.3.1 Columns

| Column         | Type                          | Description                           |
|----------------|-------------------------------|---------------------------------------|
| `id`           | `INTEGER` (PK, AUTOINCREMENT) | Unique item identifier                |
| `container_id` | `TEXT`                        | References `containers.id`            |
| `name`         | `TEXT`                        | Item name                             |
| `qty`          | `INTEGER`                     | Quantity (defaults to `1`)            |
| `note`         | `TEXT`                        | Optional free-form note               |
| `type_id`      | `TEXT` (nullable)             | References `item_types.id` (category) |

> Items always belong to a container; there are no standalone items.

---

### 3.4 Item types and dynamic fields

Dynamic metadata for items is implemented via an EAV-style schema, allowing new attributes to be introduced without modifying the core tables.



#### 3.4.1 Item types (`item_types`)

**Table:** `item_types`  
**Purpose:** Defines logical item categories.

##### 3.4.1.1 Columns

| Column | Type        | Description                                      |
|--------|-------------|--------------------------------------------------|
| `id`   | `TEXT` (PK) | Unique identifier for the item type             |
| `name` | `TEXT`      | Unique human-readable type name (e.g. `Board game`) |

#### 3.4.2 Item fields (`item_fields`)

**Table:** `item_fields`  
**Purpose:** Defines the fields attached to a given item type.

##### 3.4.2.1 Columns

| Column     | Type        | Description                                                                 |
|------------|-------------|-----------------------------------------------------------------------------|
| `id`       | `TEXT` (PK) | Unique identifier for the field                                            |
| `type_id`  | `TEXT`      | References `item_types.id`                                                 |
| `name`     | `TEXT`      | Machine key, generated via `slugify_label`, unique per type                |
| `label`    | `TEXT`      | UI label displayed in forms and detail views                               |
| `kind`     | `TEXT`      | One of: `text`, `number`, `select`, `date`, `checkbox`                     |
| `required` | `INTEGER`   | `0` or `1`; indicates whether the field is mandatory                       |
| `options`  | `TEXT`      | JSON-encoded array of options (used when `kind == "select"`)              |
| `ord`      | `INTEGER`   | Ordering index for deterministic field layout in the UI                    |

#### 3.4.3 Item field values (`item_field_values`)

**Table:** `item_field_values`  
**Purpose:** Stores per-item values for fields defined on item types.

##### 3.4.3.1 Columns

| Column     | Type      | Description                 |
|------------|-----------|-----------------------------|
| `item_id`  | `INTEGER` | References `items.id`       |
| `field_id` | `TEXT`    | References `item_fields.id` |
| `value`    | `TEXT`    | Stored value (serialized as text) |

##### 3.4.3.2 Primary key

- Composite key: `(item_id, field_id)`

---

This schema provides a flexible, extensible structure for typed item metadata while keeping the core tables stable as new item types and attributes are introduced.



## 4. QR Code Handling

QR codes are generated per container and encode only the container ID.  
This keeps printed codes stable even if container metadata (such as the name) changes.

---

### 4.1 QR Payload

The QR payload for a container is simply its ID:

```python
def qr_payload_for_container(cid: str) -> str:
    return cid
```

No URL or structured metadata is embedded in the QR itself; the application is responsible for resolving the ID to the corresponding container view.

---

### 4.2 QR Generation Helpers

Two helpers are used for QR image generation and rendering.

#### 4.2.1 `build_qr_with_label_bytes(payload, label)`

Generates a PNG image in memory that contains:

- The QR code for the given payload
- A centered label rendered below the QR code

Uses:

- `qrcode` for QR matrix generation
- Pillow (`PIL`) for image composition and text rendering

Returns raw bytes for an HTTP response body.

**Used by the dynamic endpoint:**

```text
GET /container/{cont_id}/qr.png
```

**Behavior:**

- Rebuilds the QR image for the current container name on each request.
- Responds with `image/png` and:

```text
Cache-Control: no-store, max-age=0
```

---

#### 4.2.2`save_qr_with_label(cid, label)`

Generates a QR+label PNG for the given container and writes it to disk.

**Output path:**

```text
qrcodes/<cid>.png
```

This helper is invoked when containers are created or renamed, so the on-disk label always reflects the current container name.

Files under `qrcodes/` are served as static assets via the `/qrcodes` mount.

---

### 4.3 Regeneration and Persistence

All QR images are **derived artifacts** and can be fully regenerated from:

- The container ID (`cid`)
- The current container name (`label`)


If QR images are removed, they can be recreated by:

- Triggering container creation/rename paths that call `save_qr_with_label`, or  
- Hitting a QR refresh endpoint (if exposed) that regenerates the image.

This design keeps QR code rendering deterministic and recoverable from the database, without making QR artifacts part of the persistent source tree.


## 5. TLS and Certificates

TLS support is configured via two paths defined in `app.py`:

```python
TLS_CERT_FILE = os.path.join(BASE_DIR, "cert.pem")
TLS_KEY_FILE  = os.path.join(BASE_DIR, "key.pem")
```

These files are used when starting `uvicorn` with HTTPS-enabled flags.  

---

### 5.1 mkcert Integration and `certs/` Directory

The function `_guess_mkcert_caroot()` attempts to locate mkcert’s CA root directory by calling:

```bash
mkcert -CAROOT
```

and, if needed, by probing common default locations on Linux, macOS, and Windows.

Once the mkcert CA root is found, `export_mkcert_root_only()` copies **only** the mkcert root CA public certificate into the `certs/` directory, under multiple extensions:

```text
certs/rootCA.pem
certs/rootCA.crt
certs/rootCA.cer
```

These files are then exposed by the application as follows:

**Static mount:**

```python
app.mount("/certs", StaticFiles(directory=CERTS_DIR), name="certs")
```

**Helper page for installation instructions:**

```text
GET /install-certificate
```

This allows clients on the local network to download and install the mkcert root CA in order to trust the locally issued certificates.

---

### 5.2 Security Note

- Only the mkcert **root CA public certificate** is exported into `certs/`.
- The mkcert **private key**, as well as any server-specific private keys, must **never** be copied into or committed under `certs/` or the repository.

`cert.pem` and `key.pem` are separate artifacts:

- They are used exclusively by `uvicorn` for TLS termination.
- They are expected to live alongside the application on the host filesystem.

## 6. Web Interface Overview

### 6.1 `/` — Home Map and Search

Lists top-level nodes (cabinets/wardrobes) with:

- Counts of shelves and drawers  
- Counts of containers  

**Global search:**

- Matches against:
  - container names/types  
  - node names  
  - item names  
  - item notes  
- Shows containers with matching items listed underneath

---

### 6.2 `/node/{node_id}`

Displays a single node (`Cabinet`, `Wardrobe`, `Shelf`, `Drawer`).

Shows:

- Parent node (for `Shelf` / `Drawer`)
- Child nodes
- Containers directly under this node
- Item counts per container
- Aggregate container statistics for child shelves/drawers

---

### 6.3 `/container/{cont_id}`

Displays:

- Container metadata  
- Parent node (`Shelf` / `Drawer`)  
- Top-level node (`Cabinet` / `Wardrobe`)  
- Items contained within (with type and dynamic fields)

**Actions:**

- Add / update / delete items
- Move container to a different shelf/drawer (respecting allowed types)
- Move items between containers
- Refresh QR label image

---

### 6.4 `/types` and `/types/{type_id}`

- List item types and their fields  
- Create / delete item types  
- Add, update, delete, and reorder fields for each type  

---

### 6.5 `/install-certificate`

Provides a simple page for users to download the mkcert root CA from `/certs`.

## 7. JSON Endpoints

A set of endpoints is provided for programmatic access:

### `GET /api/containers/{cont_id}`

Returns:

- `id`
- `parent_id`
- `type`
- `name`

---

### `GET /api/item-types`

Returns:

- List of item types

---

### `GET /api/item-types/{type_id}/fields`

Returns:

- List of fields, including:
  - `label`
  - `kind`
  - `options`
  - `order`

---

### `GET /api/items/{item_id}`

Returns:

- Item metadata, including dynamic field values

These endpoints are intended for future integration or extension and are **not authenticated** in the current implementation.  
For exposure beyond a trusted local network, an authentication and authorization layer should be added.

---

## 8. Security Considerations

The application is designed for a **trusted home network** environment:

- There is **no authentication or access control** implemented.
- TLS support is provided for transport security, but:
  - TLS certs/keys are managed entirely by the server.
  - the **root key must remain private**.

If exposing the application outside a home network, additional measures are recommended:

- Reverse proxy with authentication (e.g., via Nginx, Caddy, Traefik)
- Network firewall rules
- Proper certificate management and key storage