# SVG Control Protocol (SVG-CP)

## Specification Version 2.1

**Status:** Draft Specification  
**Category:** Application Protocol  
**Encoding:** UTF-8  
**Transport:** TCP (recommended) or any reliable byte stream

---

## 1. Introduction

### 1.1 Purpose

The SVG Control Protocol (SVG-CP) enables remote manipulation of an SVG scene graph through a simple, text-based command interface. Clients can create, modify, query, and delete SVG elements, manage CSS rules, and retrieve rendered output.

### 1.2 Design Philosophy

- **Stateless commands** — Each command is self-contained
- **Human-readable** — Text-based for easy debugging
- **Low overhead** — Minimal parsing required
- **Incremental updates** — Modify only what changed

### 1.3 Relationship to Existing Standards

This protocol is distinct from:

- **SVG Streaming (W3C Working Group Note, 2003)** — A media transport for pre-rendered SVG animations synchronized with timeline
- **SVG DOM (W3C Recommendation)** — Client-side scripting API
- **HTTP/2 Server Push** — Web transport mechanism

SVG-CP focuses on **interactive remote control**, not linear animation delivery.

---

## 2. Transport Protocol

### 2.1 Connection Establishment

The server MUST listen for TCP connections on a configurable port. Upon connection acceptance, the server MUST:

1. Initialize an empty SVG document model
2. Set default viewport: `width="800" height="600" viewBox="0 0 800 600"`
3. Initialize empty CSS rule store
4. Begin processing commands

### 2.2 Message Framing

Each command message follows this structure:

``` text
COMMAND-NAME [arguments...]
[optional multi-line payload]
END
```
**Rules:**

- Commands SHALL be terminated by either `END` on its own line or end-of-stream
- Multi-line payloads SHALL be delimited by `BEGIN` and `END` markers
- The `END` marker MUST appear at the beginning of a line (no leading whitespace)

### 2.3 Character Encoding

All messages MUST use UTF-8 encoding without BOM.

### 2.4 Connection Management

| Action | Behavior |
|--------|----------|
| Idle timeout | Server MAY close after 300 seconds of inactivity |
| Graceful shutdown | Server sends `QUIT` acknowledgment then closes |
| Abrupt close | Either party may close the connection at any time |

---

## 3. Data Model

### 3.1 SVG Document Structure

The server maintains an in-memory representation consisting of:

``` text
Document
├── Viewport (width, height, viewBox)
├── CSS Rule Store (selector → properties)
└── SVG Tree (elements with hierarchy)
```

### 3.2 Element Identity

Every SVG element MUST have a unique `id` attribute within the document scope. The server SHALL reject elements with duplicate IDs.

### 3.3 Grouping and Hierarchy

Special attributes control element placement:

| Attribute | Type | Description |
|-----------|------|-------------|
| `_group` | string | ID of parent group (default: `"root"`) |
| `_pos` | `first` or `last` | Insertion position within parent (`last` if omitted) |

The root group is implicitly defined and cannot be deleted.

### 3.4 CSS Rule Resolution

CSS rules SHALL be applied to elements according to standard CSS specificity rules. Rules are stored as raw text and applied during `DISPLAY` rendering.

---

## 4. Command Reference

### 4.1 Document Structure Commands

#### 4.1.1 `VIEWPORT` — Set Document Dimensions

**Syntax:**

``` txt
VIEWPORT <width> <height>
VIEWPORT <width> <height> <viewBoxX> <viewBoxY> <viewBoxW><viewBoxH>
```

**Response:**

``` txt
OK
END
```

**Example:**

``` text
VIEWPORT 1024 768
```

#### 4.1.2 `CLEAR` — Remove All Elements (Preserve CSS)

**Syntax:**

``` text
CLEAR
```

**Response:**

``` text
OK
END
```

#### 4.1.3 `RESET` — Full Document Reset

**Syntax:**

``` text
RESET
```

**Response:**

``` text
OK
END
```

**Equivalent to:** `CLEAR` + `CSS-DEL ALL` + `VIEWPORT 800 600`

#### 4.1.4 `QUIT` — Terminate Session

**Syntax:**

``` text
QUIT
```

**Response:**

``` text
OK
BYE
END
```

The server MUST close the connection after sending this response.

---

### 4.2 SVG Element Commands

#### 4.2.1 `SHP` — Create or Update Element

**Syntax:**

``` text
SHP <svg_fragment>
```

**Fragment Requirements:**
- MUST include an `id` attribute
- MAY include `_group` and `_pos` attributes (removed before insertion)
- MUST be well-formed XML

**Response:**

``` text
OK
END
```

**Error Response:**

``` text
ERROR <description>
END
```

**Examples:**

``` text
SHP <circle id="led1" cx="100" cy="100" r="30" fill="red" _group="panel"/>
SHP <rect id="bg" class="background" width="800" height="600"/>
```

#### 4.2.2 `SHP-DEL` — Delete Elements

**Syntax:**

``` text
SHP-DEL <id>
SHP-DEL <id1>,<id2>,<id3>
SHP-DEL ALL
```

**Response:**

``` text
OK
END
```

**Note:** Deleting a parent group also deletes all its children.

#### 4.2.3 `SHP-BEGIN` / `SHP-END` — Multi-line Element Creation

**Syntax:**

``` text
SHP-BEGIN
<svg_fragment_lines>
SHP-END
```

**Response:**

``` text
OK
END
```

**Example:**

``` text
SHP-BEGIN
<g id="dashboard">
<rect id="bg" width="800" height="600" fill="#1a1a2e"/>
<circle id="indicator" cx="400" cy="300" r="50" fill="red"/>
</g>
SHP-END
```

#### 4.2.4 `SHP-GET` — Query Elements

**Syntax:**

``` text
SHP-GET <id>
SHP-GET <id1>,<id2>,<id3>
SHP-GET ALL
```

**Response:**

``` text
OK
<svg_fragment>
END
```

**Example Response:**

``` text
OK
<g id="dashboard">
<rect id="bg" width="800" height="600" fill="#1a1a2e"/>
<circle id="indicator" cx="400" cy="300" r="50" fill="red"/>
</g>
END
```
---

### 4.3 CSS Commands

#### 4.3.1 `CSS` — Create or Update Rule

**Syntax:**

``` text
CSS <selector> { <properties> }
```

**Response:**

``` text
OK
END
```

**Example:**

``` text
CSS .indicator { fill: #ff0000; stroke: #990000; stroke-width: 2px; }
```

#### 4.3.2 `CSS-DEL` — Delete Rules

**Syntax:**

``` text
CSS-DEL <selector>
CSS-DEL <selector1>,<selector2>,<selector3>
CSS-DEL ALL
```

**Response:**

``` text
OK
END
```

#### 4.3.3 `CSS-BEGIN` / `CSS-END` — Multi-line CSS

**Syntax:**

``` text
CSS-BEGIN
<css_content>
CSS-END
```

**Example:**

``` text
CSS-BEGIN
.led { r: 25px; stroke-width: 2px; }
.led-green { fill: #00ff00; stroke: #009900; }
.led-red { fill: #ff0000; stroke: #990000; }
.panel { fill: #1a1a2e; rx: 10px; }
CSS-END
```

#### 4.3.4 `CSS-GET` — Query CSS Rules

**Syntax:**

``` text
CSS-GET <selector>
CSS-GET <selector1>,<selector2>,<selector3>
CSS-GET ALL
```

**Response:**

``` text
OK
<css_rules>
END
```
---

### 4.4 Output Commands

#### 4.4.1 `DISPLAY` — Render Complete SVG

**Syntax:**

``` text
DISPLAY
```

**Response:**

``` text
OK
<svg xmlns="http://www.w3.org/2000/svg" width="..." height="..." viewBox="...">
<defs>

<style> <!-- Collected CSS rules --> </style> </defs> <!-- All elements with applied classes --> </svg> END 
```

**Processing Rules:**

1. Collect all CSS rules into a `<style>` block inside `<defs>`
2. Render element tree with preserved class attributes
3. Omit special attributes (`_group`, `_pos`) from output
4. Include explicit attributes only (no computed style expansion)

------

## 5. Response Codes

| Code    | Meaning | Description                                             |
| :------ | :------ | :------------------------------------------------------ |
| `OK`    | Success | Command completed successfully                          |
| `ERROR` | Failure | Command failed; human-readable message follows          |
| `BYE`   | Closing | Sent only in response to `QUIT` before connection close |

------

## 6. Error Handling

### 6.1 Error Response Format

``` text
ERROR <category>: <description>
END
```

### 6.2 Error Categories

| Category    | Description                                   |
| :---------- | :-------------------------------------------- |
| `SYNTAX`    | Malformed command or invalid arguments        |
| `NOT_FOUND` | Referenced element or selector does not exist |
| `DUPLICATE` | Element ID already exists                     |
| `XML`       | Invalid or malformed SVG/XML                  |
| `INTERNAL`  | Server-side error                             |

### 6.3 Example Errors

``` text
ERROR NOT_FOUND: Element 'led1' does not exist
ERROR DUPLICATE: Element with id 'dashboard' already exists
ERROR XML: Unclosed tag at line 3
```

------

## 7. Formal ABNF Grammar

``` text
; SVG Control Protocol ABNF (RFC 5234)

protocol         = *command

command          = shp-command / css-command / special-command

; SVG Element Commands
shp-command      = shp-line / shp-begin / shp-get / shp-del
shp-line         = "SHP" WSP svg-fragment CRLF response
shp-begin        = "SHP-BEGIN" CRLF *svg-line "SHP-END" CRLF response
shp-get          = "SHP-GET" WSP target CRLF response svg-fragment?
shp-del          = "SHP-DEL" WSP target CRLF response

; CSS Commands  
css-command      = css-line / css-begin / css-get / css-del
css-line         = "CSS" WSP css-rule CRLF response
css-begin        = "CSS-BEGIN" CRLF *css-line "CSS-END" CRLF response
css-get          = "CSS-GET" WSP target CRLF response css-rule?
css-del          = "CSS-DEL" WSP target CRLF response

; Special Commands
special-command  = viewport / clear / reset / display / quit
viewport         = "VIEWPORT" WSP 1*DIGIT WSP 1*DIGIT [WSP 1*DIGIT WSP 1*DIGIT WSP 1*DIGIT WSP 1*DIGIT] CRLF response
clear            = "CLEAR" CRLF response
reset            = "RESET" CRLF response
display          = "DISPLAY" CRLF response svg-document?
quit             = "QUIT" CRLF response "BYE" CRLF "END"

; Generic
target           = "ALL" / id-list
id-list          = id *( "," id )
response         = "OK" CRLF "END" CRLF / error-response
error-response   = "ERROR" WSP error-category ":" WSP error-text CRLF "END" CRLF
error-category   = "SYNTAX" / "NOT_FOUND" / "DUPLICATE" / "XML" / "INTERNAL"

; Lexical Tokens
id               = 1*alphanum *( "-" / "_" / alphanum )
css-rule         = selector WSP "{" WSP *properties "}"
selector         = 1*( "%" / "." / "#" / alphanum / "-" / "_" )
svg-fragment     = *(%x20-7E)  ; printable ASCII, valid XML
WSP              = %x20 / %x09  ; space or tab
CRLF             = %x0D %x0A
```

------

## 8. Security Considerations

### 8.1 Denial of Service Prevention

Servers SHOULD implement:

| Mitigation                | Recommendation               |
| :------------------------ | :--------------------------- |
| Maximum element count     | 10,000 elements per document |
| Maximum CSS rule count    | 1,000 rules                  |
| Maximum SVG fragment size | 64 KB per command            |
| Command rate limiting     | 100 commands per second      |

### 8.2 Injection Prevention

Servers MUST validate all SVG fragments for:

- Well-formed XML
- No external entity references
- No script elements (`<script>`, `on*` attributes)

### 8.3 Resource Exhaustion

The server MAY reject:

- Elements with excessively deep nesting (>100 levels)
- CSS rules with overly complex selectors
- Viewport dimensions exceeding 4096×4096

### 8.4 Authentication and Authorization

This specification does not define authentication mechanisms. Implementations SHOULD use transport-layer security (TLS) and MAY implement session tokens or basic authentication at the application layer.

------

## 9. IANA Considerations

If this protocol is to be standardized, the following registrations would be required:

- **TCP port registration:** Recommended port TBD (e.g., 3890 for SVG-CP)
- **Service name:** svg-cp
- **Application protocol identifier:** `urn:ietf:params:svg-cp`

------

## 10. Complete Session Example

``` text
# Establish connection
[TCP connection established on port 3890]

# Configure document
CLIENT> VIEWPORT 1280 720
SERVER> OK
SERVER> END

# Define styles
CLIENT> CSS-BEGIN
CLIENT> .status-led { r: 20px; stroke-width: 2px; }
CLIENT> .status-led.active { fill: #00ff00; stroke: #009900; }
CLIENT> .status-led.inactive { fill: #333333; stroke: #666666; }
CLIENT> CSS-END
SERVER> OK
SERVER> END

# Create dashboard structure
CLIENT> SHP <g id="dashboard" _group="root"/>
SERVER> OK
SERVER> END

# Add background
CLIENT> SHP <rect id="bg" class="dashboard-bg" width="1280" height="720" fill="#1a1a2e" _group="dashboard"/>
SERVER> OK
SERVER> END

# Add multiple elements
CLIENT> SHP-BEGIN
CLIENT> <circle id="cpu-led" class="status-led active" cx="100" cy="100" _group="dashboard"/>
CLIENT> <circle id="mem-led" class="status-led active" cx="100" cy="160" _group="dashboard"/>
CLIENT> <circle id="disk-led" class="status-led inactive" cx="100" cy="220" _group="dashboard"/>
CLIENT> SHP-END
SERVER> OK
SERVER> END

# Query an element
CLIENT> SHP-GET cpu-led
SERVER> OK
SERVER> <circle id="cpu-led" class="status-led active" cx="100" cy="100"/>
SERVER> END

# Update element state
CLIENT> SHP <circle id="disk-led" class="status-led active" cx="100" cy="220" _group="dashboard"/>
SERVER> OK
SERVER> END

# Render final output
CLIENT> DISPLAY
SERVER> OK
SERVER> <svg xmlns="http://www.w3.org/2000/svg" width="1280" height="720" viewBox="0 0 1280 720">
SERVER>   <defs>
SERVER>     <style>
SERVER>       .status-led { r: 20px; stroke-width: 2px; }
SERVER>       .status-led.active { fill: #00ff00; stroke: #009900; }
SERVER>       .status-led.inactive { fill: #333333; stroke: #666666; }
SERVER>     </style>
SERVER>   </defs>
SERVER>   <g id="dashboard">
SERVER>     <rect id="bg" width="1280" height="720" fill="#1a1a2e"/>
SERVER>     <circle id="cpu-led" class="status-led active" cx="100" cy="100"/>
SERVER>     <circle id="mem-led" class="status-led active" cx="100" cy="160"/>
SERVER>     <circle id="disk-led" class="status-led active" cx="100" cy="220"/>
SERVER>   </g>
SERVER> </svg>
SERVER> END

# End session
CLIENT> QUIT
SERVER> OK
SERVER> BYE
SERVER> END
[Connection closed]
```

------

## 11. Version History

| Version | Date    | Changes                                            |
| :------ | :------ | :------------------------------------------------- |
| 2.1     | 2026-01 | IETF/W3C alignment; ABNF grammar; security section |
| 2.0     | -       | Original specification                             |

------

## 12. References

### Normative References

- [RFC 5234] Crocker, D. and P. Overell, "Augmented BNF for Syntax Specifications: ABNF", STD 68, RFC 5234, January 2008
- [RFC 3629] Yergeau, F., "UTF-8, a transformation format of ISO 10646", STD 63, RFC 3629, November 2003
- [SVG11] W3C, "Scalable Vector Graphics (SVG) 1.1 (Second Edition)", W3C Recommendation, August 2011

### Informative References

- [SVG-STREAMING] W3C, "SVG Streaming", W3C Working Group Note, 27 March 2003
- [SVG-DOM] W3C, "Document Object Model (DOM) Level 2 Core Specification", W3C Recommendation, November 2000

------

## Appendix A: Implementation Checklist

For conforming implementations:

- TCP server with configurable port
- UTF-8 encoding support
- All commands implemented as specified
- `_group` and `_pos` attribute handling
- CSS specificity and cascading
- Error responses with categories
- `CLEAR` and `RESET` semantics
- `DISPLAY` with `<style>` aggregation
- Connection idle timeout
- Security mitigations (rate limiting, size limits)

## Appendix B: MIME Type Registration (Proposed)

When serving SVG-CP over HTTP/WebSocket, the following media type is proposed:

| Field                           | Value                         |
| :------------------------------ | :---------------------------- |
| Type name                       | application                   |
| Subtype name                    | svg-cp+json                   |
| Required parameters             | none                          |
| Optional parameters             | `charset` (default UTF-8)     |
| Encoding considerations         | binary (UTF-8 text)           |
| Security considerations         | See Section 8                 |
| Interoperability considerations | Requires SVG-capable renderer |

------

*This specification is provided as a draft for discussion and implementation feedback.*