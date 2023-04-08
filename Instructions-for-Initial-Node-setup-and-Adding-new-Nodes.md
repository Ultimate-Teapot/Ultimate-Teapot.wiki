Before starting, make sure you're able to install requirements.txt, make migrations, and run the server using manage.py. Also create a superuser first.

1) Start by going to the admin page, and click on "Groups". This should open the groups page and give you the option to create a new group. 

2) Create a group called "node" (case-sensitive).

3) Exit and go into the page for "Users". Select the superuser you created and scroll down to the two boxes for groups. You should see the "node" group you just created in the left box. Select it and click the right arrow to make the superuser part of that group. Click "Save" at the bottom of the screen. 

3a) Note that for every new server you connect to, this process will have to be repeated. You could just give them the admin credentials if you wanted to, but it is recommended you make a new User for each node, and give that group that User's credentials. This is how Basic Auth is implemented.

4) Navigate to the "Node" object page on the admin page. Create a new node, and on that node, set host to be the full root of the webservice, and include /main/api/ to the end of it. Set type to BASIC, and set username/password to the credentials you set for the superuser. Set token to null, it won't be used.

4a) For each group you connect to, you will need to set up that service as a new Node. Simply put in the credentials they give you. Note that if they use Token Authentication, whatever you put in the token field will be used as the authentication header for each API request. So this may look like "Token <token>". Check with that team to make sure. 

Now you should be all set!