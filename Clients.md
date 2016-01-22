#### Everyone in the organization can access the organization's client show and index page
Goto: http://vcn-sms-new.herokuapp.com/

Login as: account2@account.com

password: ask Ryan for one

1. Client checking:
  1. Attempt to edit or create a client
    1. If cannot manage client:
      * Kick to root page
    2. Else:
      * Can render the form
2. Client's creation
  1. If phone_number enter in or already existed.
    * Return to new form page with errors
  2. Else: 
    * Able to submit and create a new client
3. Client's editing
  1. change phone number to the one already existed within the provider
    * Error occur
  2. else
    * Updated normally
4. Deleting clients
  * Multiple delete:
    1. Check on the clients that you want to delete
    2. Press delete
    3. The checked clients will be gone
  * single client:
    1. Goto the Client's page
    2. Press delete
    3. Will return to Client index page
5. Adding client to groups
  1. Check on the clients that you want to add to group
  2. Select a group
  3. Click add Selected client to groups
  4. The clients should appear in the group page

