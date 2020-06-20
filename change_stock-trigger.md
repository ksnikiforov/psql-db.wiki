This function decreases stock of the item if it was purchased.\
If the item is not available, the function raises `EXEPTION`\
There is an opposite function that reverts this change if the order was cancelled - [status_update](https://github.com/ksnikiforov/psql-db/wiki/status_update-trigger).
```sql
CREATE FUNCTION public.change_stock() RETURNS trigger
    LANGUAGE plpgsql
    AS $$
DECLARE
		st integer;
BEGIN
    SELECT stock from comic_book where NEW.book_id=comic_id
    INTO st;

    IF st <= 0 THEN
        RAISE EXCEPTION 'Item selected is not available';
    ELSIF st < NEW.quanity THEN
    	RAISE EXCEPTION 'Selected quanity is more than available';
    ELSE
    	UPDATE comic_book SET stock = stock-NEW.quanity WHERE comic_id=NEW.book_id;
        RETURN NEW;
    END IF;
END;
$$;
```

The function is then run before each insert
```sql
CREATE TRIGGER check_stock 
BEFORE INSERT ON public.purchased_book 
FOR EACH ROW EXECUTE FUNCTION public.change_stock();
```