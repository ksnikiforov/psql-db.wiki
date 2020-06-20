Selects top comics by decade.\
To get the decade we use `extract(decade)` method.\
This code can also be found [here](https://github.com/ksnikiforov/psql-db/blob/master/useful_queries/top_comics_by_decade.sql).

```sql
select * 
from (
    select comic_id, rating, stock, extract(decade from release_date) as decade 
    from comic_book 
    order by decade desc, rating desc) as foo 
where rating > 7;
```