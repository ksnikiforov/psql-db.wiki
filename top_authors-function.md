Usage:\
`select * from top_authors(3, 'Horror')`\
The first parameter is a filter on how much books an author has\
The second is the genre of the comic you want to search (optional)\
\
This request first makes a table of comics with selected genre
```sql
select comic_book.comic_id from comic_book, genre
where $2=genre.genre
and comic_book.comic_id=genre.comic_id
```
\
Then we only perform a search on only those films and calculate an average rating for each author using `ceil(avg(rating))` to get whole numbers.\
Finally, we sort the result by those values.\
\
Here is the full code:

```sql
CREATE OR REPLACE FUNCTION public.top_authors(book_num integer, genre text DEFAULT ''::text)
 RETURNS TABLE(author_id integer, author_name text, author_surname text, average_rating numeric)
 LANGUAGE plpgsql
AS $function$
BEGIN
    RETURN QUERY
    select foo.author_id, name, surname, avg_rating from (
        select author_book.author_id, ceil(avg(rating)) as avg_rating
        from comic_book, author_book
        where comic_book.comic_id=author_book.comic_id
        and ($2 = ''
        or comic_book.comic_id in (select comic_book.comic_id from comic_book, genre
                                    where $2=genre.genre
                                    and comic_book.comic_id=genre.comic_id))
        group by author_book.author_id
        having count(comic_book.comic_id) >= $1
        order by author_book.author_id asc
    ) as foo, authors
    where foo.author_id = authors.author_id
    order by avg_rating desc;
end;
$function$
```