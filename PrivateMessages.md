We ignore extra fields and you only need to provide fields marked as required.
Also, we consider a nulled field, an empty set, and the absence of a field as
the same thing. Contents without required fields will be ignored.

Please note that private messages don't use threads, but are organized based
on `in_reply_to`.

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>actions</td>
            <td>Array</td>
            <td>Possible actions for this content</td>
        </tr>
        <tr>
            <td>attachments</td>
            <td>Array</td>
            <td><em>Required unless body is present.</em> An array of objects containing the url or a base64 content and the associated filename for each attachment**. Example: `[{ "url": "https://www.dimelo.com/brand.png" }]` or `[{ "content": "iVBORw0KGgoAAAANSUhEUgAAAfUAAAH2CAIAAAD", "filename": "master.jpg" }]`</td>
        </tr>
        <tr>
            <td>author</td>
            <td>Hash</td>
            <td><em>Required</em> An User object</td>
        </tr>
        <tr>
            <td>body</td>
            <td>String</td>
            <td><em>Required unless attachments are present.</em> Maximum size is 20k characters.</td>
        </tr>
        <tr>
            <td>categories</td>
            <td>Array</td>
            <td>Example: `["TV", "Internet"]`</td>
        </tr>
        <tr>
            <td>created_at</td>
            <td>DateTime</td>
            <td>Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)</td>
        </tr>
        <tr>
            <td>context_data</td>
            <td>Hash</td>
            <td>A hash having the (expected) form: {'field_name' => 'value'}. The keys must be [a-zA-Z_\-].
Example: `{"country": "Germany", "age": "34", "fruits": ["Apple", "Pear"]}`</td>
        </tr>
        <tr>
            <td>display_url</td>
            <td>String</td>
            <td>A full URI where anyone can see the specific comment</td>
        </tr>
        <tr>
            <td>format</td>
            <td>String</td>
            <td>html or text. Default on html if not specified</td>
        </tr>
        <tr>
            <td>latitude</td>
            <td>Float</td>
            <td>Example: -74.044642</td>
        </tr>
        <tr>
            <td>longitude</td>
            <td>Float</td>
            <td>Example: 40.689060</td>
        </tr>
        <tr>
            <td>id</td>
            <td>String</td>
            <td><em>Required</em></td>
        </tr>
        <tr>
            <td>in_reply_to_id</td>
            <td>String</td>
            <td>It has to be a valid content ID if present.</td>
        </tr>
        <tr>
            <td>ip</td>
            <td>String</td>
            <td>Example: `1.2.3.4`</td>
        </tr>
        <tr>
            <td>recipient</td>
            <td>Hash</td>
            <td><em>Required</em> An User object</td>
        </tr>
        <tr>
            <td>updated_at</td>
            <td>DateTime</td>
            <td>Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)</td>
        </tr>
    </tbody>
</table>

** For .mp4 attachments you can disambiguate the type ("audio" or "video") by specifying it in the object. Example: `{ "url": "https://www.dimelo.com/song.mp4", "type": "audio" }`


When we post a private message, we'll send the following attributes:

<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Type</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
       <tr>
            <td>attachments</td>
            <td>Array</td>
            <td>Example: `[{ "url": "https://www.dimelo.com/brand.png", type: "image" }]`</td>
        </tr>
        <tr>
            <td>author_id</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>body</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>categories</td>
            <td>Array</td>
            <td></td>
        </tr>
        <tr>
            <td>created_at</td>
            <td>DateTime</td>
            <td>Example: `2012-10-01T17:18:40Z`</td>
        </tr>
        <tr>
            <td>format</td>
            <td>string</td>
            <td>Example: "html"</td>
        </tr>
        <tr>
            <td>id</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>in_reply_to_id</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>ip</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>recipient_id</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>updated_at</td>
            <td>DateTime</td>
            <td>Example: `2012-10-01T17:18:40Z`</td>
        </tr>
    </tbody>
</table>
