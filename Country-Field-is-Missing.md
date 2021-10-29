````
select r.name as region_name, l.name as location_name, l.state as loation_state, l.country as location_country,m.name as machine_name, m.id as machine_id from location_machine_xrefs x inner join locations l on (l.id = x.location_id) inner join machines m on (m.id = x.machine_id) inner join regions r on (l.region_id = r.id) where l.country in('United States');
````