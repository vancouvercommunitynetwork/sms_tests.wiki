All should able to access the messages index and show page

Goto: http://vcn-sms-staging.herokuapp.com/

1. Users' role doesn't allow them to send messages:
  1. redirect them to root_page with unauthorized message
1. Users' role that allow them to send messages:
  1. Creating messages:
    1. Able to render new message page and it's form
    2. Scenarios where messages won't be sent: 
      1. Selected broadcast as message type but no categories selected: 
      2. Selected groups as message type but no Groups selected.
      3. Insufficient Credits, ask Ryan for that one.