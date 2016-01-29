## There each role can have none or one or more of these privileges:
Goto: http://vcn-sms-new.herokuapp.com/

Login as: account5@example.com

password: ask for one




  1. Can they manage clients
  2. Can they manage staffs
  3. Can they manage roles
  4. Can they manage groups
  5. Can they sent messages
  6. Are they organization admins (if this option is check, they can do everything)
<p> A role can be created without any of the option checked, but not recommended </p>


1. Checking user's prilvige:
  1. If cannot manage roles:
    * Kick to root page
  1. Else:
    * Able to access roles' new,show,edit and index page
1. New Role Creation:
  1. Name not enter in or already existed.
    * Return to new form page with errors
  2. otherwise Able to submit and create a new staff
2. Deleting Roles:
  1. Attempt to delete the only admin role or last role
    * error occur
  2. Able to delete the role