---
name: acumatica-gi-odata
description: Read Acumatica ERP Generic Inquiry (GI) results through GI-based OData. Use when data comes from a GI, or for querying, exporting, or reporting through /api/odata/gi.
---

# Acumatica GI-based OData

Source: Acumatica Help, "Accessing the Exposed Inquiry Results Through OData" (9 topics) and "Preparation of an Inquiry for Exposure", read 2026-12-28.
Sections marked **[not from source]** are additions. Verify them against your instance.

## Rules for the agent

1. Never guess a GI, field, or parameter name. Look it up in `$metadata`.
2. A GI with parameters must be called through its `_WithParameters` name. The plain name can return an empty result with no error.
3. **A `200 OK` with no body is a failure, not "no records".** A real empty result has `"value": []`.
4. Never filter or sort on a formula field. It triggers that silent failure.
5. No `$expand`, `$count`, or `IsOf()`.
6. Page with `$orderby` + `$top` + `$skip`.
7. Read credentials from environment variables. Use HTTPS. Never put credentials in URLs or logs.
8. **[not from source]** Use GET only, and send requests one at a time.

## Connection

| Item | Value |
|---|---|
| Base URL | `<instance URL>/t/<TenantName>/api/odata/gi` |
| List of exposed GIs | `GET <base>` |
| Metadata (XML) | `GET <base>/$metadata` |
| Auth | HTTP Basic (Acumatica username and password, without the tenant name). OAuth 2.0 is also supported. |

- `<TenantName>` is the tenant's **login name** (form SM203530, or the User menu).
- Encode spaces as `%20`, in tenant and GI names.
- The list may include GIs you cannot read. Data follows your access rights.
- **Licensing:** a Basic-auth OData sign-in counts as a regular (concurrent) user, not an API session (form SM604000).

## Making a GI available

1. The GI must be published (it has a screen ID).
2. Select **Expose via OData** on form SM208000.
3. Give the user at least **View Only** access to the inquiry.

Predefined GIs whose titles start with `BI` can be exposed, and the `BI` role grants access to them.

## Discovering GIs, fields, and parameters

| Metadata element | Meaning |
|---|---|
| `EntitySet Name` | GI name to use in the URL |
| `EntityType` / `Property` | The GI's result columns |
| `PropertyRef` | Key fields of the underlying tables (may not be result columns) |
| `FunctionImport Name` (`..._WithParameters`) | Name to use when passing parameters |
| `Function` / `Parameter` | The parameters of that GI |

Field names come from the **English display names**: invalid characters and spaces are removed (`Account Name` becomes `AccountName`), and a leading digit gets `_` (`2Update` becomes `_2Update`).

## Query recipes

All paths are relative to the base URL.

| Goal | Request |
|---|---|
| All results | `BI-Customer` |
| GI name with spaces | `Customer%20Contacts` |
| With parameters | `ItemAvailabilityData_WithParameters(InventoryID='AALEGO500')` |
| Parameter alias (awkward characters) | `DBStorageDetailsByItemWarehouseLocation_WithParameters(Warehouse=@1)?@1='WHOLESALE'` |
| Filter and sort | `SO-BI-SalesOrdersForYear?$filter=Customer eq 'GOODFOOD' and OrderTotal ge 1000&$orderby=OrderTotal asc` |
| Changed since a date | `Modified%20Stock%20Items?$filter=ItemStatus eq 'Active' and LastModifiedOn gt 2026-12-27` |
| Batch | `BI-Customer?$orderby=CustomerID&$skip=500&$top=500` |

Use straight quotes. Some examples on the help site show curly quotes, which are typographic.

## Data notes

- **Status values can differ from DAC OData.** The GI example returns `'Active'` where the DAC example uses `'AC'`. Check real values before filtering.
- **Numbers can arrive as strings** (`"QtyOnHand": "1999.000000"`). Parse them as decimals.
- **CD values can be space-padded** (`"MAIN "`). Trim them.
- **Custom and user-defined fields** appear only if added to the GI's results grid.
- **Multiple kinds of detail lines:** create one exposed GI per kind and join client-side.
- **[not from source]** For totals, group inside the GI rather than pulling every row.

## Excel, Power BI, CORS

- Excel: Data > Get Data > From Other Sources > From OData Feed, choose Basic, enter the base URL. Excel sorts after download, so order can differ from Acumatica.
- Power BI: the documented route goes through Excel (load the feed, model it in Power Pivot, upload the file). Access follows the user's role rights on each GI.
- CORS (browser apps only): enabled for all origins by default, in the `cors` section of `Web.config`. Saving that file restarts the site.

## GI or DAC?

| Use GI when | Use DAC when |
|---|---|
| The joins and calculated columns already exist in a GI | You need raw table data with no setup |
| You want a curated, permissioned view for BI | You need `$expand` to related records |
| | You need `$count` in filters, or deleted or archived records (documented for DAC only) |

Neither source section says which is faster. Time both on a real query.

## Helper script

Save as `acu_gi.py`. Standard library only.

```bash
export ACU_URL="https://example.com/erp" ACU_TENANT="MyTenant"
export ACU_USER="..."; read -rs ACU_PASSWORD; export ACU_PASSWORD
uv venv
uv run acu_gi.py list
uv run acu_gi.py fields "Customer Contacts"
uv run acu_gi.py get "Customer Contacts" '$top=5'
uv run acu_gi.py get "ItemAvailabilityData_WithParameters(InventoryID='AALEGO500')"
```

```python
"""Small read-only client for Acumatica GI-based OData."""
import base64, os, sys, urllib.parse, urllib.request
import xml.etree.ElementTree as ET
from pathlib import Path

BASE = (f"{os.environ['ACU_URL'].rstrip('/')}/t/"
        f"{urllib.parse.quote(os.environ['ACU_TENANT'])}/api/odata/gi")
CACHE = Path(f".acu-gi-metadata-{os.environ['ACU_TENANT']}.xml")


def fetch(path: str) -> bytes:
    token = base64.b64encode(
        f"{os.environ['ACU_USER']}:{os.environ['ACU_PASSWORD']}".encode()).decode()
    req = urllib.request.Request(f"{BASE}/{path}",
                                 headers={"Authorization": f"Basic {token}"})
    with urllib.request.urlopen(req, timeout=600) as resp:
        body = resp.read()
    if not body.strip():
        sys.exit("ERROR: empty body. The query is unsupported (formula field in "
                 "$filter/$orderby?). This does NOT mean there are no records.")
    return body


def metadata() -> list:
    """All metadata elements. Delete the cache file after changing a GI."""
    if not CACHE.exists():
        CACHE.write_bytes(fetch("$metadata"))
    return list(ET.parse(CACHE).iter())


def tag(el) -> str:
    return el.tag.split("}")[-1]


def list_gis() -> None:
    for el in metadata():
        if tag(el) in ("EntitySet", "FunctionImport"):
            print(el.get("Name"))


def fields(name: str) -> None:
    els = metadata()
    sets = {e.get("Name"): e.get("EntityType") for e in els if tag(e) == "EntitySet"}
    if name not in sets:
        sys.exit(f"No GI named {name!r}. Run: list")
    type_name = sets[name].split(".")[-1]
    for el in els:
        if tag(el) == "EntityType" and el.get("Name") == type_name:
            for p in el:
                if tag(p) == "Property":
                    print(f"field  {p.get('Name')}: {p.get('Type')}")
    for imp in els:
        if tag(imp) == "FunctionImport" and imp.get("EntitySet") == name:
            func = imp.get("Function").split(".", 1)[-1]
            print(f"call as {imp.get('Name')}")
            for el in els:
                if tag(el) == "Function" and el.get("Name") == func:
                    for p in el:
                        if tag(p) == "Parameter":
                            print(f"param  {p.get('Name')}: {p.get('Type')}")


def get(name: str, params: list[str]) -> None:
    path = urllib.parse.quote(name, safe="()='@,")
    query = "&".join(
        f"{k}={urllib.parse.quote(v, safe=chr(36) + '(),;=/:')}"
        for k, v in (p.split("=", 1) for p in params))
    sys.stdout.write(fetch(f"{path}?{query}" if query else path).decode())


if __name__ == "__main__":
    cmd, *args = sys.argv[1:]
    if cmd == "list":
        list_gis()
    elif cmd == "fields":
        fields(args[0])
    else:
        get(args[0], args[1:])
```
