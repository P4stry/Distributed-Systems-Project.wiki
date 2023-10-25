### Message format

In this project, all message would in the json format.

#### For the request message

The format is as following: 

{"operation": operation(String), "parameter_1": parameter_1(Any type), "parameter_2": parameter_2(Any type), ...}

The client would only accept any legal operation provided by it.

In the at-most-once mode, request id would be added into the request message before sending it out, and the format of request message is as following:

{"requestId":requestId(int), operation": operation(String), "parameter_1": parameter_1(Any type), "parameter_2": parameter_2(Any type), ...}

#### For the reply message

For the response to read or write operation, the format is as following:{"isSuccess":isSuccess(bool),"content":content(String)}

isSuccess denotes if the request is successfully performed by the server. If it is true, the content would be the data client needs to read or the file after updating. If it is false, the content would be the error message which would inform the client which type of error occurs on the server.

For the response to other operations, the format is different, I would take the response to the request "get file attribute" as an example:

{"T_mserver":t_mserver(int), "length":length(int)}

The variable t_mserver denotes the last modified time of a file on the server. It is a timestamp recorded in the server side. If its value is -1, this shows that the file exists and does not modified after the server is initialized. The variable length denotes the size of the specific files, which is calculated in bytes.

### Marshaling and Unmarshaling

The logic of marshaling and Unmarshaling is wrote in Data_process.py. The implementation of marshaling is function serialize and the implementation of unmarshaling is function deserialize. Since the project is wrote in Python, I mainly consider 4 types of data structure(set, dictionary, list and tuple) and 3 types of data(int, string and bool). And they also cover all data types and data structures I used in the project. Before marshaling, the data is in json format, and after marshaling, all data will be turned into string. After that, string would be turned into bytes so that it could be sent out. I design a protocol to marshal different data types data structures into different forms and unmarshal corresponding string back to different data types. The process would run recursively until all data types and data structures are handled.

#### Marshaling

##### For dictionary

Before marshaling, the format is as following, the data type is dictionary: {key, value}

After marshaling, the format is as following, the data type is string: "length:\<class 'dict'\>{length:\<data_type>key:length:\<data_type\>value}", and its

The value of length at the beginning denotes the length of string begins from ":" to the end which is "}" in dictionary. And \<class 'dict'\> denotes the origin type of data. The first "length" after "{" denotes the length of string begins form ":" to the end of the string of key, and the second "length after "{" denotes the length of string begins from ":" to the end of the string of value.

**Example**:

Before marshaling:

{"isSuccess":False, 1:2}

After marshaling:

"99:<class 'dict'>{22:<class 'str'>isSuccess:19:<class 'bool'>False14:<class 'int'>1:14:<class 'int'>2}"


##### For list

Before marshaling, the format is as following, the data type is list: [element_1,element_2]

After marshaling, the format is as following, the data type is string: "length:\<class 'list'\>[length:\<data_type\>element_1length:\<data_type\>element_2]"

The value of length at the beginning denotes the length of string begins from ":" to the end which is "]" in list. And \<class 'list'\> denotes the origin type of data. The first "length" after "[" denotes the length of string begins from ":" to the end of the string of element_1, and the second "length" after "[" denotes the length of string begins from ":" to the end of the string of element_2

**Example**:

Before marshaling:

[1,'2',False]

After marshaling:

"72:<class 'list'>[14:<class 'int'>114:<class 'str'>219:<class 'bool'>False]"


##### For set

Before marshaling, the format is as following, the data type is set: {element_1,element_2}

After marshaling, the format is as following, the data type is string: "length:<class 'set'>{length:\<data_type\>element_1length:\<data_type\>element_2}"

The basic marshaling logic is similar to the marshaling in list type

**Example**:

Before marshaling:

 {1,'A',False}

After marshaling(the order of elements is changed since the property of set):

"71:<class 'set'>{19:<class 'bool'>False14:<class 'int'>114:<class 'str'>A}"


##### For tuple

Before marshaling, the format is as following, the data type is tuple: (element_1, element_2)

After marshaling, the format is as following, the data type is string: "length:<class 'tuple'>(length:\<data_type>element_1length:\<data_type>element2)"

The basic marshaling logic is similar to the marshaling in list type

**Example**:

Before marshaling:

(1,'A',False)

After marshaling:

"73:<class 'tuple'>(14:<class 'int'>114:<class 'str'>A19:<class 'bool'>False)"


##### For basic date types(int, string, bool)

Before marshaling, the format is as following, the data type is int / string / bool

After marshaling, the format is as following, the data type is string: "length:\<class 'int'\>value" / "length:\<class 'str'\>value" "length:\<class 'bool'\>value" 

The value of length at the beginning denotes the length of string begins from ":" to the end of the string of value, the type behind "class" denotes the data type before marshaling

##### Nesting of different data structures

The input data structure would be marshaled recursively until all basic data types(int, string, bool) in it is marshaled. And the marshaling of different data structures would follow their corresponding rules as we mentioned above. The string which returns by the marshaling would place into the proper position of the whole string.

**Example**:

Before marshaling:

{"isSuccess":False, "test_data":[1,'A',(2,'B'),{3,'C'},{4:'D'}]}

After marshaling:

"304:<class 'dict'>{22:<class 'str'>isSuccess:19:<class 'bool'>False22:<class 'str'>test_data:210:<class 'list'>[14:<class 'int'>114:<class 'str'>A51:<class 'tuple'>(14:<class 'int'>214:<class 'str'>B)49:<class 'set'>{14:<class 'int'>314:<class 'str'>C}51:<class 'dict'>{14:<class 'int'>4:14:<class 'str'>D}]}"


#### Unmarshaling

For unmarshaling, function deserialize would process the string derived from function serialize recursively until it finds the basic data types(int, string, bool), and would unmarshal these basic data types first. After all basic data types in a data structure is processed, the function would unmarshal the entire data structure and place the element previously got into the proper position of the data structure.

**Example**:

Before unmarshaling:

"304:<class 'dict'>{22:<class 'str'>isSuccess:19:<class 'bool'>False22:<class 'str'>test_data:210:<class 'list'>[14:<class 'int'>114:<class 'str'>A51:<class 'tuple'>(14:<class 'int'>214:<class 'str'>B)49:<class 'set'>{14:<class 'int'>314:<class 'str'>C}51:<class 'dict'>{14:<class 'int'>4:14:<class 'str'>D}]}"

After unmarshaling:

{"isSuccess":False, "test_data":[1,'A',(2,'B'),{3,'C'},{4:'D'}]}

## 