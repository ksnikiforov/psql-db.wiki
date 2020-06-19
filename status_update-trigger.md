This is a trigger that works in combination with [change_stock](https://github.com/ksnikiforov/psql-db/wiki/change_stock-trigger) trigger.\
As change stock removes quantity from the stock that was ordered, this function returns it back in cases where the order was cancelled (No stock was physically removed)\
\
To do this we simply detect if the value is cancelled `NEW.status = 'canceled'` and add the stock back where it was `SET stock = (stock+quanity)` \
\
Another thing this function does is automatically log every change into a log database, for further analysis.
```sql
INSERT INTO log (time, description, purchase_id) VALUES (CURRENT_TIMESTAMP, NEW.status, NEW.purchase_id);
```
\
\
Here is the full code:
```sql
CREATE FUNCTION public.status_update() RETURNS trigger
    LANGUAGE plpgsql
    AS $$
BEGIN
    IF NEW.status != OLD.status OR (TG_OP = 'INSERT') THEN
        INSERT INTO log (time, description, purchase_id) VALUES (CURRENT_TIMESTAMP, NEW.status, NEW.purchase_id);
        IF NEW.status = 'canceled' THEN
            CREATE TEMP TABLE tabletemp (id integer, quanity integer);
            INSERT INTO tabletemp
            SELECT pb.book_id, quanity FROM purchase as p, purchased_book as pb
            WHERE p.purchase_id = pb.purchase_id
            AND customer_id = NEW.customer_id;
            
            UPDATE comic_book as cb
            SET stock = (stock+quanity)
            FROM tabletemp
            WHERE cb.comic_id = tabletemp.id;
            DROP TABLE tabletemp;
        END IF;
    END IF;
RETURN NULL;
END;
$$;
```
\
\
Creating a trigger on `purchase` database that contains all purchases
```sql
CREATE TRIGGER status_upgrade 
AFTER INSERT OR UPDATE ON public.purchase 
FOR EACH ROW 
EXECUTE FUNCTION public.status_update();
```