---
name: acumatica-dac-odata
description: Read Acumatica ERP data through DAC-based OData (v4.0). Use for querying, exporting, reporting on, or syncing Acumatica records, DACs, or $metadata.
---

# Acumatica DAC-based OData

Source: Acumatica Help, "Accessing DACs Through OData" (10 topics), read 2026-12-28.
Sections marked **[not from source]** are additions. Verify them against your instance.

## Rules for the agent

1. Never guess a DAC, field, or navigation property name. Look it up in `$metadata` first.
2. Check filter restrictions before using a field in `$select` or `$filter`.
3. Always send `$select`. Filter on the server with `$filter`, not in client code.
4. Test a new query with `$top=5` before pulling everything.
5. Page large pulls with `$orderby` + `$skip` + `$top`.
6. No aggregation (`$apply`, sum, group by). Aggregate client-side.
7. Read credentials from environment variables. Never write them into code, URLs, or logs.
8. **[not from source]** Use GET only, and send requests one at a time.

## Connection

| Item | Value |
|---|---|
| Base URL | `<instance URL>/t/<TenantName>/api/odata/dac` |
| List of DACs | `GET <base>` |
| Metadata (XML) | `GET <base>/$metadata` |
| Auth | HTTP Basic (Acumatica username and password). OAuth 2.0 is also supported. |

- `<TenantName>` is the tenant's **login name**: Tenants form (SM203530), Login Name column, or the User menu. Encode spaces as `%20`.
- Users see only what their UI access rights allow.
- **Licensing:** a Basic-auth OData sign-in counts as a regular (concurrent) user, not an API session. See License Monitoring Console (SM604000).
- Password fields come back encrypted.

## Discovering the schema

`$metadata` is very large and slow to fetch. Download it once, cache it, and search it. Do not read the whole file into context.

| Metadata element | Meaning |
|---|---|
| `EntityType Name` (inside `Schema Namespace`) | A DAC |
| `Property` | A field and its type |
| `NavigationProperty` `<Entity>Collection` | Detail records (one-to-many), e.g. `SOLineCollection` |
| `NavigationProperty` `<Entity>By<Field>` | A related record, e.g. `BAccountByCustomerID` |
| `Org.OData.Core.V1.Description` | Display name of a DAC or field (match business terms here) |
| `Cap.FilterRestrictions` | Fields that cannot be filtered or selected |

A DAC can be addressed by short name (`SOOrder`) or full name with underscores (`PX_Objects_SO_SOOrder`). Prefer the full name.

### Filter restrictions

- A field listed in `NonFilterableProperties` is neither filterable nor selectable.
- If the annotation has `<PropertyValue Property="Filterable" Bool="false"/>`, fields declared on that DAC cannot be used in `$filter` or `$select`. Inherited fields still can, unless listed in `NonFilterableProperties`.

## Query recipes

All paths are relative to the base URL.

| Goal | Request |
|---|---|
| All records | `SOOrder` |
| One record by key | `SOOrder(OrderType='SO',OrderNbr='000058')` |
| Choose fields | `PX_Objects_AR_Customer?$select=AcctCD,AcctName,CustomerClassID` |
| Filter | `SOOrder?$filter=OrderType eq 'IN'` |
| Batch | `PX_Objects_IN_INSiteStatus?$orderby=InventoryID&$skip=50&$top=500` |

Without `$orderby`, batches are sorted by key fields, ascending.

### Related data (`$expand`)

```
SOOrder?$filter=OrderType eq 'IN'&$expand=SOLineCollection
SOOrder?$expand=BAccountByCustomerID
PX_Objects_AR_Customer?$select=AcctCD,AcctName
  &$expand=ContactByDefBillContactID($select=EMail,Phone1),
           AddressByDefAddressID($select=AddressLine1,City,State,PostalCode)
```

- Separate several navigation properties with commas.
- Maximum expansion depth is 3 by default (`maxExpansionDepth` on the `odata` tag in `Web.config`).
- **[not from source]** Standard OData separates options inside the parentheses with `;`, e.g. `($select=LineNbr;$top=5)`. Test before relying on it.

### Filtering on related data

| Goal | `$filter` value (on `SOOrder`) |
|---|---|
| Has a billing address | `SOAddressByBillAddressID ne null` |
| Field of a related record | `SOAddressByBillAddressID/AddressID eq 37` |
| Has any line | `SOLineCollection/Any()` |
| Any line matches | `SOLineCollection/Any(x: x/LineNbr eq 2)` |
| Every line matches | `SOLineCollection/All(x: x/LineNbr ne 2)` |
| Line count | `SOLineCollection/$count eq 3` |

## Common business queries

Customers with contact and address: see the `$expand` example above.

Stock quantities for one item:

```
PX_Objects_IN_INSiteStatus?$select=QtyOnHand,QtyAvail
  &$expand=InventoryItemByInventoryID($select=InventoryCD,Descr),INSiteBySiteID($select=SiteCD)
  &$filter=InventoryID eq 41
```

Active stock items changed since a point in time:

```
PX_Objects_IN_InventoryItem
  ?$select=InventoryCD,Descr,ItemStatus,LastModifiedDateTime,BaseUnit
  &$expand=INSiteByDfltSiteID($select=SiteCD),
           INItemClassByItemClassID($select=ItemClassCD),
           INSiteStatusCollection($select=QtyOnHand)
  &$filter=StkItem eq true and ItemStatus eq 'AC'
           and LastModifiedDateTime ge 2026-12-27T00:00:00Z
```

**[not from source]** The docs use `LastModifiedDateTime eq <date>`. The field is a timestamp, so use `ge` for "changed since".

## Multilingual and custom fields

- Language: send `Accept-Language: fr-FR` or add `locale=fr-FR` to the URL. The URL parameter wins. With neither, you get the default language.
- Custom and user-defined fields: use them by name, like any other field.

## Archived and deleted records

| Need | How |
|---|---|
| Include archived records | Header `PX-ApiArchive: SHOW` |
| Include soft-deleted records | Header `PX-ApiDeleted: SHOW`, select `DeletedDatabaseRecord` |
| List removed records | `SOOrder/px.GetDeletedRecords()?$filter=DeleteDate ge 2024-11-01T00:00:00Z` |

- Soft-deleted records exist only if the table has a `DeletedDatabaseRecord` column.
- `px.GetDeletedRecords()` works only for DACs added on form **SM207010** (Tables to Track Deleted Records). It returns NoteID and removal time, not the record.

### Incremental sync pattern

1. Pull records with `LastModifiedDateTime ge <last sync time>`.
2. Pull `px.GetDeletedRecords()` for the same window and remove by NoteID (so store NoteID).
3. **[not from source]** Save the sync start time, overlap windows slightly, and upsert by key.

## CORS (browser apps only)

Enabled by default for all origins, in the `cors` section of `Web.config`. OData needs the headers `DataServiceVersion`, `MaxDataServiceVersion`, `OData-Version`, `OData-MaxVersion`.

## Gotchas [not from source]

- CD values can be space-padded (`"MAIN      "` or `"AALEGO500 "`). Trim after reading.
- Status fields hold stored codes (`'AC'`), not the labels shown in the UI.
- Check field-name casing in metadata (the docs show both `Email` and `EMail`).
- URL-encode query values. A `+` in a time zone offset must be `%2B`.
- DAC queries return raw tables. Calculated values and joins that a screen or GI shows may not be there.

## DAC or GI? [not from source]

- **DAC** (this file): direct access to any permitted table, no setup in Acumatica.
- **GI** (`<instance URL>/t/<TenantName>/api/odata/gi`): returns a Generic Inquiry that was exposed via OData. Better when the joins and calculations already exist in a GI.
- The source section does not say DACs are faster. Time both on a real query before deciding.

## Helper script

Save as `acu.py`. Standard library only.

```bash
export ACU_URL="https://example.com/erp" ACU_TENANT="MyTenant"
export ACU_USER="..."; read -rs ACU_PASSWORD; export ACU_PASSWORD
uv venv
uv run acu.py find SOOrder                  # fields, navigation, restrictions
uv run acu.py get SOOrder '$top=5' '$select=OrderType,OrderNbr'
```

```python
"""Small read-only client for Acumatica DAC-based OData."""
import base64, os, sys, urllib.parse, urllib.request
import xml.etree.ElementTree as ET
from pathlib import Path

BASE = (f"{os.environ['ACU_URL'].rstrip('/')}/t/"
        f"{urllib.parse.quote(os.environ['ACU_TENANT'])}/api/odata/dac")
CACHE = Path(f".acu-metadata-{os.environ['ACU_TENANT']}.xml")


def fetch(path: str) -> bytes:
    token = base64.b64encode(
        f"{os.environ['ACU_USER']}:{os.environ['ACU_PASSWORD']}".encode()).decode()
    req = urllib.request.Request(f"{BASE}/{path}",
                                 headers={"Authorization": f"Basic {token}"})
    with urllib.request.urlopen(req, timeout=600) as resp:
        return resp.read()


def find(term: str) -> None:
    """Print DACs whose name or full name matches term exactly, else by substring."""
    if not CACHE.exists():
        CACHE.write_bytes(fetch("$metadata"))
    types = []
    for schema in ET.parse(CACHE).iter():
        if schema.tag.endswith("}Schema"):
            for el in schema:
                if el.tag.endswith("}EntityType"):
                    full = f"{schema.get('Namespace')}.{el.get('Name')}".replace(".", "_")
                    types.append((el.get("Name"), full, el))
    t = term.lower()
    hits = [x for x in types if t in (x[0].lower(), x[1].lower())]
    if not hits:
        names = [x[1] for x in types if t in x[1].lower()]
        print("\n".join(names) or "No match")
        return
    for _, full, el in hits:
        print(f"== {full}")
        for child in el:
            kind = child.tag.split("}")[-1]
            if kind in ("Property", "NavigationProperty"):
                label = next((a.get("String") for a in child if a.get("String")), "")
                print(f"  {child.get('Name')}: {child.get('Type')} {label}")
    print("Check Cap.FilterRestrictions for these DACs in", CACHE)
    wanted = {n for short, full, _ in hits for n in (short, full)}
    for el in ET.parse(CACHE).iter():
        target = el.get("Target", "").split("/")[-1].split(".")[-1]
        if el.get("Name") in wanted or target in wanted:
            for node in el:
                if "FilterRestrictions" in node.get("Term", ""):
                    print(ET.tostring(node, encoding="unicode"))


def get(dac: str, params: list[str]) -> None:
    query = "&".join(
        f"{k}={urllib.parse.quote(v, safe=chr(36) + '(),;=/:')}"
        for k, v in (p.split("=", 1) for p in params))
    sys.stdout.write(fetch(f"{dac}?{query}").decode())


if __name__ == "__main__":
    cmd, name, *rest = sys.argv[1:]
    find(name) if cmd == "find" else get(name, rest)
```
