**The function uses any number of text parameters.**\
Usage:
```sql
select * from top_by_genre('Horror', 'Science', 'Drama')
```
\
First, it searches for all geners that match all tags from parameters.
Cardinality is used, as count does not work with lists. 
Cardinality is valid for this situation, as the input is only intended to be 1d array.
If count is the same as number of parameters, that means comic has all genres.
```sql
select comic_id from genre where genre = ANY($1)
GROUP BY comic_id
HAVING count(*) = cardinality($1)
```
\
Then we simply combine table from the previous query and return the comics ordered by rating.
Here is the full function.
```sql
CREATE OR REPLACE FUNCTION public.top_by_genre(VARIADIC arr text[])
 RETURNS TABLE(id integer, comic text, stars integer)
 LANGUAGE plpgsql
AS $function$
begin
    return query
    select comic_book.comic_id, comic_book.title, comic_book.rating
    from comic_book,
         (select comic_id from genre where genre = ANY($1)
          GROUP BY comic_id
          HAVING count(*) = cardinality($1)) as foo
    where comic_book.comic_id = foo.comic_id
    order by comic_book.rating desc;
end;
$function$
```