Usage:
```sql
select * from rating_recalculation()
```

Recalculates rating in the `comic_book` table using data from `reviews` table.\
Simply takes average rating for each book and sets the `rating` column in table `comic_book` to it.
```sql
CREATE FUNCTION public.rating_recalculation() RETURNS void
    LANGUAGE plpgsql
    AS $$
begin
    update comic_book
    set rating = stars from(select comic_id, avg(rating) as stars
                            from reviews
                            group by comic_id) as foo
    where comic_book.comic_id = foo.comic_id;
end;
$$;
```