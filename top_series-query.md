This function selects the top `series`.\
The series consist of many comics, for example, Spider-Man series has thousands.\
We calculate the average for the series from the score and then order the output.\
This code can also be found [here](https://github.com/ksnikiforov/psql-db/blob/master/useful_queries/top_series.sql).
```sql
select name 
from series 
where series_id in (
  select series_id 
  from (
    select series_id, avg(rating) 
    from comic_book 
    group by series_id) as foo);
```
