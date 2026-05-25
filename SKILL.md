---
name: generating-chiner-models
description: Use when generating or aligning CHINER model (.chnr.json) files from OceanBase/Oracle database metadata. Includes entity alignment, type mapping, Chinese name backfill, and table addition.
---

# Generating CHINER Models

## Overview

CHINER produces JSON model files (.chnr.json). This skill covers generating or aligning a CHINER model from an OceanBase/Oracle database: reading metadata, creating/updating entities, mapping Oracle types to CHINER types, and backfilling Chinese names from DB comments.

## Workflow

Six steps, executed sequentially:

1. **Query DB Metadata** — ALL_TAB_COLUMNS, ALL_TAB_COMMENTS, ALL_COL_COMMENTS
2. **Align Existing Entities** — Match CHINER entities to DB tables, update field types/lengths/nullable/defaults
3. **Add Missing Tables** — Create CHINER entities for DB tables not in model
4. **Backfill Chinese Names** — Set defName from ALL_TAB_COMMENTS / ALL_COL_COMMENTS
5. **Map Oracle Types to CHINER Types** — Convert DATA_TYPE to CHINER notation
6. **Verify** — Check no empty type/defName remains

## Oracle → CHINER Type Mapping

| Oracle | CHINER type | Attributes |
|--------|-------------|------------|
| VARCHAR2(n) | varchar | length=n |
| CHAR(n) | char | length=n |
| NUMBER(p,s) | number | precision=p, scale=s |
| DATE | datetime | (none) |
| **CLOB** | **varchar2** | (no length) |
| NVARCHAR2(n) | nvarchar2 | length=n |
| BLOB | blob | (none) |
| FLOAT | float | (none) |
| TIMESTAMP | datetime | (none) |

**CRITICAL:** CLOB maps to `varchar2`, never `clob`. This is the most commonly violated rule.

## Python Implementation

### Step 1: Align Existing Entities

```python
# Build case-insensitive lookup from ALL_TAB_COLUMNS
db_cols = {}
for r in columns_data['rows']:
    tn = r['TABLE_NAME'].upper()
    cn = r['COLUMN_NAME'].upper()
    db_cols.setdefault(tn, {})[cn] = r

# For each CHINER entity, match by defKey (case-insensitive)
for ent in model['entities']:
    tn = ent['defKey'].upper()
    if tn not in db_cols:
        continue
    table_cols = db_cols[tn]
    for f in ent.get('fields', []):
        cn = f['defKey'].upper()
        if cn in table_cols:
            cinfo = table_cols[cn]
            f['nullable'] = cinfo['NULLABLE'] == 'Y'
            f['defaultValue'] = cinfo['DATA_DEFAULT'] or ''
```

### Step 2: Add Missing Tables

```python
# Compare DB tables vs model entities (case-insensitive)
model_tables = {e['defKey'].upper() for e in model['entities']}
exclude_pattern = re.compile(r'.*\d$|.*copy\d*$', re.IGNORECASE)

for tn in sorted(all_db_tables):
    if tn in model_tables:
        continue
    if exclude_pattern.match(tn):
        continue  # skip digit-suffixed or copy tables
    # Create new CHINER entity
    entity = {
        'defKey': tn.lower(),
        'defName': '',
        'fields': [],
    }
    for cinfo in sorted(db_cols[tn].values(), key=lambda x: x.get('COLUMN_ID', 0)):
        entity['fields'].append({
            'defKey': cinfo['COLUMN_NAME'].lower(),
            'defName': '',
            'nullable': cinfo['NULLABLE'] == 'Y',
            'defaultValue': cinfo['DATA_DEFAULT'] or '',
        })
    model['entities'].append(entity)
```

### Step 3: Map Types

```python
def oracle_to_chiner_type(dt, length, precision, scale):
    dt = dt.upper()
    if dt == 'VARCHAR2':
        return 'varchar', int(length), None, None
    elif dt == 'CHAR':
        return 'char', int(length), None, None
    elif dt == 'NUMBER':
        p = int(precision) if precision else None
        s = int(scale) if scale else None
        return 'number', None, p, s
    elif dt == 'DATE':
        return 'datetime', None, None, None
    elif dt == 'CLOB':
        return 'varchar2', None, None, None  # NOT clob
    elif dt == 'NVARCHAR2':
        return 'nvarchar2', int(length), None, None
    elif dt == 'BLOB':
        return 'blob', None, None, None
    elif dt in ('FLOAT',):
        return 'float', None, None, None
    elif dt in ('TIMESTAMP', 'TIMESTAMP(6)'):
        return 'datetime', None, None, None
    return dt.lower(), None, None, None
```

### Step 4: Backfill Chinese Names

```python
# Build case-insensitive lookups from ALL_TAB_COMMENTS / ALL_COL_COMMENTS
tab_comments = {k.upper(): v for k, v in tab_comments_orig.items()}
col_comments = {}
for tn, cols in col_comments_orig.items():
    col_comments[tn.upper()] = {ck.upper(): cv for ck, cv in cols.items()}

for ent in model['entities']:
    tn = ent['defKey'].upper()
    if tn in tab_comments and tab_comments[tn]:
        ent['defName'] = tab_comments[tn]
    for f in ent.get('fields', []):
        cn = f['defKey'].upper()
        cm = col_comments.get(tn, {})
        if cn in cm and cm[cn]:
            f['defName'] = cm[cn]
```

## Key Decisions

- **CLOB → varchar2**: CLOB columns keep varchar2 type in the model
- **Table exclusion**: Exclude tables ending with digits (`_260309`) or containing `_copy<number>` — these are backup/copy tables
- **Case matching**: Always case-insensitive (model=lowercase, DB=UPPERCASE)
- **Null comment handling**: Leave defName empty if DB comment is NULL

## Verification

```python
empty_types = 0
empty_names = 0
for e in model['entities']:
    for f in e.get('fields', []):
        if not f.get('type'):
            empty_types += 1
            print(f"NO TYPE: {e['defKey']}.{f['defKey']}")
        if not f.get('defName'):
            empty_names += 1
print(f"Empty types: {empty_types}, Empty names: {empty_names}")
```

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| CLOB mapped to clob | Must be varchar2 |
| Case mismatch in lookup | Normalize to .upper() on both sides |
| Including digit-suffixed tables | Add regex exclusion for `\d$` |
| Not setting nullable/defaultValue | Read from ALL_TAB_COLUMNS.NULLABLE and DATA_DEFAULT |
