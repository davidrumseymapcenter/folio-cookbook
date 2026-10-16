# FOLIO Cookbook

A repoisitory for collecting scripts and queries for DBeaver

## Flag generator

This SQL snippet generates flags from barcodes

```sql
WITH data_590 AS (
SELECT * FROM folio_source_record.marc__t
WHERE field = '590'
)
SELECT
   h.call_number,
   item.enumeration,
   inst.title,
   item.barcode,
   pub.publication_place || ' : ' || pub.publisher || ', ' || pub.date_of_publication AS imprint,
   ll.location_name,
   inst.hrid,
   marc."content"
FROM folio_inventory.instance__t AS inst
       LEFT JOIN folio_inventory.holdings_record__t AS h ON h.instance_id = inst.id
       LEFT JOIN folio_derived.locations_libraries AS ll ON h.permanent_location_id = ll.location_id
       LEFT JOIN folio_inventory.item__t AS item ON item.holdings_record_id = h.id
       LEFT JOIN folio_derived.instance_publication AS pub ON pub.instance_id = inst.id
       LEFT JOIN data_590 AS marc ON marc.instance_id = inst.id
       WHERE item.barcode in ('[BARCODE]',
'[BARCODE]',
'[BARCODE]')
```

## Holdings and item HRIDs from instance HRID

This SQL snippet will give you the holdings and item HRIDs from the instance HRID.

```sql
select
inst.hrid,
hrt.hrid,
it.hrid 
from folio_inventory.instance__t as inst
left join folio_inventory.holdings_record__t as hrt on hrt.instance_id = inst.id
left join folio_inventory.item__t as it on it.holdings_record_id = hrt.id
where hrt.permanent_location_id != 'b0a1a8c3-cc9a-487c-a2ed-308fc3a49a91' and inst.hrid in ('[HRID]',
'[HRID]',
'[HRID]')
```

## Permanent storage location from HRID

This SQL snippet will give you the permanent storage location of the item from the instance HRID. 

```sql
SELECT
	inst.hrid,
	hrt.call_number,
	ll.location_name 
FROM folio_inventory.instance__t as inst
	LEFT JOIN folio_inventory.holdings_record__t as hrt on hrt.instance_id = inst.id
	LEFT JOIN folio_derived.locations_libraries AS ll ON hrt.permanent_location_id = ll.location_id
	WHERE inst.hrid in ('[HRID]',
'[HRID]',
'[HRID]')
```
## Permanent storage location, call number, and barcode from HRID

```sql
SELECT
	inst.hrid,
	hrt.call_number,
	ll.location_name,
	it.barcode 
FROM folio_inventory.instance__t as inst
	LEFT JOIN folio_inventory.holdings_record__t as hrt on hrt.instance_id = inst.id
	LEFT JOIN folio_derived.locations_libraries AS ll ON hrt.permanent_location_id = ll.location_id
	LEFT JOIN folio_inventory.item__t as it on it.holdings_record_id = hrt.id
	WHERE inst.hrid in ('[HRID]',
	'[HRID]',
	'[HRID]')
```

## Are these things in the SDR?

```sql
WITH data_590 AS (
SELECT * FROM folio_source_record.marc__t
WHERE field = '856' and sf = 'u')
SELECT
   h.call_number,
   item.enumeration,
   inst.title,
   item.barcode,
   pub.publication_place || ' : ' || pub.publisher || ', ' || pub.date_of_publication AS imprint,
   ll.location_name,
   inst.hrid,
   marc."content"
FROM folio_inventory.instance__t AS inst
       LEFT JOIN folio_inventory.holdings_record__t AS h ON h.instance_id = inst.id
       LEFT JOIN folio_derived.locations_libraries AS ll ON h.permanent_location_id = ll.location_id
       LEFT JOIN folio_inventory.item__t AS item ON item.holdings_record_id = h.id
       LEFT JOIN folio_derived.instance_publication AS pub ON pub.instance_id = inst.id
       LEFT JOIN data_590 AS marc ON marc.instance_id = inst.id
       WHERE inst.hrid in ('[HRID]',
'[HRID]',
'[HRID]')
```

## URIs from HRID

To check for the presence of 856 fields, which would let you know if something has been digitized.

```sql
select a.jsonb ->> 'hrid' as hrid, a.jsonb -> 'electronicAccess' as uri from folio_inventory.instance__ as a
inner join (
	select id from folio_inventory.instance__t
	where hrid in ('[HRID]','[HRID]')
```

## UUIDs from HRID

```sql
select inst.hrid, inst.id
from folio_inventory.instance__t as inst
where inst.hrid in ('[HRID]','[HRID]')
```
## PLN lookup

```sql
WITH rumsey AS (
    SELECT hrt.id, hrt.instance_id, hrt.permanent_location_id
    FROM folio_inventory.holdings_record__t AS hrt
    INNER JOIN folio_derived.locations_libraries AS ll
        ON ll.location_id = hrt.permanent_location_id
    WHERE ll.location_code = 'RUM-W7-CASE-MD'
)
SELECT rumsey.instance_id, t.instance_note
FROM rumsey
INNER JOIN folio_derived.instance_notes AS t
    ON t.instance_id = rumsey.instance_id
WHERE t.instance_note LIKE ANY (ARRAY['%16823.000%', [%PLN%'])
```
