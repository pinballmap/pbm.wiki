````
select r.name as region_name, l.id as location_id, l.website as location_website, l.name as location_name, m.name as machine_name, m.id as machine_id from location_machine_xrefs x inner join locations l on (l.id = x.location_id) inner join machines m on (m.id = x.machine_id) inner join regions r on (l.region_id = r.id) where l.website ilike '%m.facebook%';
````