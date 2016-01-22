Goto: http://vcn-sms-new.herokuapp.com/

Login as: ask Ryan

password: ask Ryan for one



* Adding a new neighbourhood
  1. Click on Neighbourhood tab
  2. Click on "New Neighbourhood"
  3. Scenarios:
    1. Enter neighbourhood and city didn't exist before
      - result should pass and a new neighbourhood is added
    2. Enter new neighbourhood but use an existing city
      - result should pass and a new neighbourhood is added
    3. Enter existing neighbourhood but use an new city
      - result should pass and a new neighbourhood is added
    4. enter an existing neighbourhood and existing city but the combination didn't exist
      - result should pass and a new neighbourhood is added
    5. enter existing neighbourhood and city combination
      - result should not pass and gives an error message
* Editing an existing neighbourhood
  1. Click on Neighbourhood tab
  2. Click on one of the neighbourhoods
  3. Scenarios:
    1. Enter neighbourhood and city didn't exist before
      - result should pass and the neighbourhood is updated
    2. Enter new neighbourhood but use an existing city
      - result should pass and the neighbourhood is updated
    3. Enter existing neighbourhood but use an new city
      - result should pass and the neighbourhood is updated
    4. enter existing neighbourhood and existing city but the combination didn't exist
      - result should pass and the neighbourhood is updated
    5. enter existing neighbourhood and city combination
      - result should not pass and gives an error message
    6. enter same neighbourhood and city combination
      - result should pass
