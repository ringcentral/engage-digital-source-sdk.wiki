We ignore extra fields and you only need to provide fields marked as required.
Also, we consider a nulled field, an empty set, and the absence of a field as
the same thing. Contents without required fields will be ignored.

|     Name     |   Type   | Description                                                                                                                                                               |
| :----------: | :------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   actions    |  Array   | Possible actions for this content. Example: `["show", "reply"]`                                                                                                           |
|    author    |   Hash   | **_Required_** _unless no_content option activated_                                                                                                                       |
|     body     |  String  | **_Required_** _unless no_content option activated_ Maximum size is 20k characters.                                                                                       |
|  categories  |  Array   | Example: `["TV", "Internet"]`                                                                                                                                             |
|  created_at  | DateTime | Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)                                                                                                        |
| context_data |   Hash   | A hash having the (expected) form: `{'field*name' => 'value'}`. The keys must be [a-zA-Z*\-]. Example: `{"country": "Germany", "age": "34", "fruits": ["Apple", "Pear"]}` |
| display_url  |  String  | A full URI where anyone can see the specific comment                                                                                                                      |
|    format    |  String  | html or text. Default on html if not specified                                                                                                                            |
|      id      |  String  | **_Required_**                                                                                                                                                            |
|      ip      |  String  | Example: `1.2.3.4`                                                                                                                                                        |
|    title     |  String  |
|  updated_at  | DateTime | Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)                                                                                                        |

When we post a thread, we'll send the following attributes:

|    Name    |   Type   | Description                     |
| :--------: | :------: | ------------------------------- |
| author_id  |  String  |
|    body    |  String  |
| categories |  Array   |
| created_at | DateTime | Example: `2012-10-01T17:18:40Z` |
|   format   |  string  | Example: "text"                 |
|     id     |  String  |
| sender_name|  String  | Example: "Ms. Fiora Dupont from RingCentral, Inc."     |
|   title    |  String  |
| updated_at | DateTime | Example: `2012-10-01T17:18:40Z` |
