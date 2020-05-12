# Data sources

## ioo.coop

One of the first questions I had when I joined the project in January 2020 was: is there any real world data we can use in the map and directory? The answer was in the affirmative and I began by importing the ioo.coop data. There was a lot of manual manipulation to do: trim leading and following spaces, parse addresses into cities and countries, and a __lot__ of other standardization as data entry at ioo.coop was largely freeform.

An unfinished task was to try and convert ioo.coop _Activities_ into Directory _Sectors_. The Directory uses the same taxonomy as the Resource Library and some Activities lined up exactly with Sectors. But many did not. Luckily, ioo.coop Activities were all lower case so they were easy to query using `SIMILAR TO '[a-z]%'`.

This query schlepped the leftover Activities into the Organization.notes field.

```
UPDATE mdi_organization o
    SET notes = ss.notes
FROM (
    SELECT o.id AS oid, concat('ioo.coop "Activities": ', string_agg(s.name,', ' ORDER BY s.name)) AS notes
    FROM mdi_organization o
    JOIN mdi_organization_sectors os on os.organization_id = o.id
    JOIN mdi_sector s on s.id = os.sector_id
    WHERE s.name SIMILAR TO '[a-z]%'
    GROUP BY o.id) ss
WHERE ss.oid = o.id
;
```

All non-taxonomy Sectors were then purged from the database.

```
DELETE
FROM mdi_organization_sectors os
WHERE os.sector_id IN (
    SELECT id
    FROM mdi_sector
    WHERE name SIMILAR TO '[a-z]%'
    )
;

DELETE
FROM mdi_sector
WHERE name SIMILAR TO '[a-z]%'
;
```

Organizations imported from the ioo.coop without a Sector in the Resource Library taxonomy can be identified using this query:

```
SELECT o.name, o.source_id, os.id
FROM mdi_organization o
LEFT JOIN mdi_organization_sectors os ON os.organization_id = o.id
WHERE os.id IS NULL
ORDER BY o.name
;
```

## Ecosystem 2020 Survey

Adding people to `auth_users`. Finessing `middle_name` manually.

```
INSERT INTO auth_user (date_joined, username, first_name, last_name, email, password, is_superuser, is_staff, is_active, middle_name, country, address, bio, city, notes, postal_code, state, updated_at, url, source_id, affiliation, field_of_study, projects, phone, has_profile)
SELECT a, d, b, c, d, MD5(random()::text), false, false, false, '', '', '', '', '', '', '', '', now(), '', 3, '', '', '', '', false
FROM surveys_ecosystem2020
WHERE d IN (
    SELECT d
    FROM surveys_ecosystem2020
    WHERE d like '%@%' AND id > 30
    EXCEPT
    SELECT email
    FROM auth_user)
ORDER BY a
ON CONFLICT (email) DO NOTHING
;
```