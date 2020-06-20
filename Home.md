1. Triggers
   * [change_stock](https://github.com/ksnikiforov/psql-db/wiki/change_stock-trigger) - Checks if the quanity ordered is actually available and subtracts it
   * [status_update](https://github.com/ksnikiforov/psql-db/wiki/status_update-trigger) - Returns quantity to the stock if the order was canceled
   * [check_purchase](https://github.com/ksnikiforov/psql-db/wiki/check_purchase-trigger) - Checks for the delivered order before user leaves a review
2. Functions
   * [top_authors](https://github.com/ksnikiforov/psql-db/wiki/top_authors-function) - Returns the top authors list. Accepts genre and number of books written as parameters.
   * [top_by_genre](https://github.com/ksnikiforov/psql-db/wiki/top_by_genre-function) - Returns top comics by genre. Supports any number of input parameters.
   * [rating_recalculation](https://github.com/ksnikiforov/psql-db/wiki/rating_recalculation-function) - Recalculates rating based on reviews.
3. SQL queries
   * [top_comics_by_decade](https://github.com/ksnikiforov/psql-db/wiki/top_comics_by_decade-query)
   * [top_series](https://github.com/ksnikiforov/psql-db/wiki/top_series-query)
   * [top_employees](https://github.com/ksnikiforov/psql-db/wiki/top_employees-query)