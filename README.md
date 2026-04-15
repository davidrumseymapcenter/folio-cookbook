# FOLIO Cookbook

A repoisitory for collecting scripts and queries that work with Folio

## The best one

This SQL snippet does this...

```sql
SELECT * FROM users WHERE id = 1;
```

## The second best one

This SQL snippet does something else...

```sql
SELECT bib_id, title, author
FROM marc_records
WHERE field_tag = '245'
  AND subfield_code = 'a';
```
