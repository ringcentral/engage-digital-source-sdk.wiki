We ignore extra fields and you only need to provide fields marked as required.
Also, we consider a nulled field, an empty set, and the absence of a field as
the same thing.  Contents without required fields will be ignored.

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
            <td></td>
        </tr>
        <tr>
            <td>author</td>
            <td>Hash</td>
            <td><em>Required unless no_content option activated</em></td>
        </tr>
        <tr>
            <td>body</td>
            <td>String</td>
            <td><em>Required unless no_content option activated</em> Maximum size is 20k characters.</td>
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
            <td>Example: `-74.044642`</td>
        </tr>
        <tr>
            <td>longitude</td>
            <td>Float</td>
            <td>Example: `40.689060`</td>
        </tr>
        <tr>
            <td>id</td>
            <td>String</td>
            <td><em>Required</em></td>
        </tr>
        <tr>
            <td>ip</td>
            <td>String</td>
            <td>Example: `1.2.3.4`</td>
        </tr>
        <tr>
            <td>title</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>updated_at</td>
            <td>DateTime</td>
            <td>Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)</td>
        </tr>
    </tbody>
</table>

When we post a thread, we'll send the following attributes:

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
            <td>Example: "text"</td>
        </tr>
        <tr>
            <td>id</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>title</td>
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
