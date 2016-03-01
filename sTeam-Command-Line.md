#FAQ
- Why do we need command line for sTeam?

  to access the server while it is running, inspect the data it has stored and make adhoc changes.

- What utilities does sTeam command line provide to the user?

  it primarily provides proxy objects to the same objects in the server.  
  function calls on these objects are sent to the server and the result is sent back.

- What dependencies do we need to execute the sTeam command line? 

  the COAL protocol implementation which is part of the server code.

- How to access the sTeam command line?  

  run ./debug.pike in the tools directory of the server installation.

- How to execute commands in the sTeam command line?  

  start with getting an object:  

        me;  
        OBJ("/home/steam");  
        GROUP("steam");  
        USER("root");  

  then call functions on that object.

- What are the different commands which can be executed on the command line?  

  any function that the object supports.  
  check the source sTeam classes in /server/classes/  
  in addition there are special function only available in the client, such as create(); which allow you to create new objects.

- What errors can user face while running sTeam in command line mode?  

  if you run a function that takes to many server resources, the connection drops.

- What new features can be implemented in sTeam command line?  

  see the ideas page.