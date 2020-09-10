We ignore extra fields and you only need to provide fields marked as required.
Also, we consider a nulled field, an empty set, and the absence of a field as
the same thing. Contents without required fields will be ignored.

|      Name      |   Type   | Description                                                                                                                                                                                                                                                                                                      |
| :------------: | :------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    actions     |  Array   | Possible actions for this content. Example: `["show", "reply"]`                                                                                                                                                                                                                                                  |
|  attachments   |  Array   | **_Required unless body is present._** An array of objects containing the url or a base64 content and the associated filename for each attachment\*\*. Example: `[{ "url": "https://www.ringcentral.com/brand.png" }]` or `[{ "content": "iVBORw0KGgoAAAANSUhEUgAAAfUAAAH2CAIAAAD", "filename": "master.jpg" }]` |
|     author     |   Hash   | **_Required_** An User object                                                                                                                                                                                                                                                                                    |
|      body      |  String  | **_Required unless attachments are present._** Maximum size is 20k characters.                                                                                                                                                                                                                                   |
|   categories   |  Array   | Example: `["TV", "Internet"]`                                                                                                                                                                                                                                                                                    |
|   created_at   | DateTime | Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)                                                                                                                                                                                                                                               |
|  context_data  |   Hash   | A hash having the (expected) form: {'field*name' => 'value'}. The keys must be [a-zA-Z*\-]. Example: `{"country": "Germany", "age": "34", "fruits": ["Apple", "Pear"]}`                                                                                                                                          |
|  display_url   |  String  | A full URI where anyone can see the specific comment                                                                                                                                                                                                                                                             |
|     format     |  String  | html or text. Default on html if not specified                                                                                                                                                                                                                                                                   |
|       id       |  String  | **_Required_**                                                                                                                                                                                                                                                                                                   |
| in_reply_to_id |  String  | It has to be a valid content ID if present.                                                                                                                                                                                                                                                                      |
|       ip       |  String  | Example: `1.2.3.4`                                                                                                                                                                                                                                                                                               |
|   language     |  String  | Example: `en`                                                                                                                                                                                                                                                                                               |
|   thread_id    |  String  | **_Required_** If the option `messages.unthreaded` is set this field will be ignored                                                                                                                                                                                                                             |
|   updated_at   | DateTime | Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)                                                                                                                                                                                                                                               |

\*\* For .mp4 attachments you can disambiguate the type ("audio" or "video") by specifying it in the object. Example: `{ "url": "https://www.ringcentral.com/song.mp4", "type": "audio" }`

When we post a message, we'll send the following attributes:

|      Name      |   Type   | Description                                                                    |
| :------------: | :------: | ------------------------------------------------------------------------------ |
|  attachments   |  Array   | Example: `[{ "url": "https://www.ringcentral.com/brand.png", type: "image" }]` |
|   author_id    |  String  |                                                                                |
|      body      |  String  |                                                                                |
|   categories   |  Array   |                                                                                |
|   created_at   | DateTime | Example: `2012-10-01T17:18:40Z`                                                |
|     format     |  string  | Example: "text"                                                                |
| in_reply_to_id |  String  |                                                                                |
| sender_name    |  String  |Example: "Jane from RingCentral"                              |
|   thread_id    |  String  | Unless the `messages.unthreaded` option is set                                 |
|   updated_at   | DateTime | Example: `2012-10-01T17:18:40Z`                                                |
