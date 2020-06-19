This function checks if the user has a `delivered` purchase containing item before leaving a review.

First we create a table of all comics purchased by customer with status `delivered` and save into a `cond` variable.

```sql
SELECT NEW.comic_id IN (SELECT pb.book_id from customers as c, purchase as p, purchased_book as pb
                        WHERE c.customer_id=NEW.customer_id
                        AND c.customer_id=p.customer_id
                        AND p.purchase_id=pb.purchase_id
                        AND p.status='delivered')
```
\
Then we compare it against a `NEW` value.
Here is the full code:
```sql
CREATE FUNCTION public.check_purchase() RETURNS trigger
    LANGUAGE plpgsql
    AS $$
DECLARE
		cond bool;
BEGIN
    SELECT NEW.comic_id IN (SELECT pb.book_id from customers as c, purchase as p, purchased_book as pb
                            WHERE c.customer_id=NEW.customer_id
                            AND c.customer_id=p.customer_id
                            AND p.purchase_id=pb.purchase_id
                            AND p.status='delivered')
    INTO cond;
    
		IF NOT cond THEN
    		RAISE EXCEPTION 'Users can not leave reviews without confirmed purchase';
    ELSE
    		RETURN NEW;
    END IF;
END;
$$;
```
\
Creating a `BEFORE INSERT` trigger on `reviews` table
```sql
CREATE TRIGGER check_purchase 
BEFORE INSERT ON public.reviews 
FOR EACH ROW EXECUTE FUNCTION public.check_purchase();
```