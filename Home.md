# command to view the parameter

'show parameter processes;'

<img width="600" height="251" alt="image" src="https://github.com/user-attachments/assets/16cda8ff-99ea-4373-8f9d-35aea0e8f85d" />

# parameter are of 2 types 1 static parameter and 2 dynamic parameter

# how to check that change in parameter will take into effect immediately or need to bounce back the database

'select name, ISSYS_MODIFIABLE from v$parameter;'

<img width="699" height="490" alt="image" src="https://github.com/user-attachments/assets/836696a0-87a6-4164-95a7-4bcb6a2d157b" />

'select name, ISSYS_MODIFIABLE from v$parameter where name='processes';'

<img width="715" height="151" alt="image" src="https://github.com/user-attachments/assets/773274fc-3c66-40f6-b8d6-c78b177dd3b2" />


# change the processes from 300 to 400

'alter system set processes=400 scope=spfile';

- This will fail because processes has ISSYS_MODIFIABLE = FALSE (it requires restart).
- If IMMEDIATE, it applies instantly to all sessions.
- If DEFERRED, new sessions will use the new format, but current sessions won’t change until they reconnect.

<img width="560" height="219" alt="image" src="https://github.com/user-attachments/assets/c4732f69-4d29-4206-8e2e-67a6b7bb7d0d" />

'show parameter sql_trace;'

<img width="590" height="88" alt="image" src="https://github.com/user-attachments/assets/334462e1-e2ab-4f3b-9989-fb1550da1321" />


'alter system set sql_trace=TRUE scope = both;'

<img width="548" height="127" alt="image" src="https://github.com/user-attachments/assets/f4a4b2dc-e759-4568-94ee-116dddb37a54" />

purpose Enables SQL tracing for performance diagnostics.
- When set to TRUE, Oracle generates detailed trace files in the USER_DUMP_DEST directory. These files capture SQL execution statistics, waits, and resource usage.
by default it is set true

# create spfile from pfile

'create pfile from spfile;'

# create spfile from pfile

create spfile from pfile;

# create spfile from pfile

create spfile='/u02/spfileorcl.ora' from pfile='/u01/app/oracle/product/19.0.0/dbhome_1/dbs';













