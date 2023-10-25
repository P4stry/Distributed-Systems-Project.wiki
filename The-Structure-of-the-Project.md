- ### Client

  - Global variable of client (Client_GLOBAL.py)
  - Interface of Client (Client.py)
  - Get shared file list (Client_Get_file_list.py)
  - Read file (Client_Read_file.py)
  - Write file (Client_Write_file.py)
    - Insert (function write_insert)
    - Append (function write_append)
  - Caching  (Client_Caching.py)
  - Get file attribute (Client_Get_file_attr.py)
  - Register monitor (Client_Register_Monitor.py)
  - Wait for notifications from the server (Client_Wait_notification.py)
  - Send request and receive response (Client_Send_and_Receive.py)

- ### Server

  - Global variable of client (Server_GLOBAL.py)
  - Interface of Server (Server.py)
  - Get shared file list (Server_Get_file_list.py)
  - Read file (Server_Read_file.py)
  - Write file (Server_Write_file.py)
    - Insert (function write_insert)
    - Append (function write_append)
  - Get file attribute (Server_Get_file_attr.py)
  - Register monitor and call back registered clients (Server_Monitor.py)

- ### Data processing (Data_process.py)

  - Marshaling (function serialize)
  - Unmarshaling (function deserialize)