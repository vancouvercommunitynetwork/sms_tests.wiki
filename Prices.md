### Assume you have admin powers
Goto: http://vcn-sms-staging.herokuapp.com/

1. Attempt to edit or create a price
  1. If not admin:
    * Kick to root page
  2. Else:
    * Can render the form
2. price's creation
  1. If name not enter in or already existed or price is not enter.
    * Return to new form page with errors
  2. Else:
    * Able to submit and create a new price
3. price's editing
  1. change name to the one already existed or set price to negative
    - Error occur
  2. else
    - Updated normally
4. Deleting price
    1. Goto the price's page
    2. Press delete
    3. Will return to price index page
    4. The targeted price should be gone