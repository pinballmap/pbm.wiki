`update locations set name=rtrim(name) where name ~ '\s+$';`

`update locations set street=rtrim(street) where street ~ '\s+$';`

`update locations set city=rtrim(city) where city ~ '\s+$';`

`update locations set zip=rtrim(zip) where zip ~ '\s+$';`

`update locations set state=rtrim(state) where state ~ '\s+$';`

`update locations set website=rtrim(website) where website ~ '\s+$';`

`update locations set phone=rtrim(phone) where phone ~ '\s+$';`

Previous Issue: https://github.com/scottwainstock/pbm/issues/654

also look for double white space `select name from locations where name like '%  %';`