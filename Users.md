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
            <td>id</td>
            <td>String</td>
            <td><em>Required, ID of the author on the third party system (yours). User with the same ID will be considered to be the same identity in Engage Digital</em></td>
        </tr>
        <tr>
            <td>firstname</td>
            <td>String</td>
            <td>Firstname of the user if you can provide it</td>
        </tr>
        <tr>
            <td>lastname</td>
            <td>String</td>
            <td>Lastname of the user if you can provide it</td>
        </tr>
        <tr>
            <td>screenname</td>
            <td>String</td>
            <td><em>Required</em> Name we display for this user</td>
        </tr>
        <tr>
            <td>avatar_url</td>
            <td>String</td>
            <td></td>
        </tr>
        <tr>
            <td>email</td>
            <td>String</td>
            <td>confirmed email of the user, can be used to send email PM if no PM mechanism is supported</td>
        </tr>
        <tr>
            <td>home_phone</td>
            <td>String</td>
            <td>home phone number</td>
        </tr>
        <tr>
            <td>mobile_phone</td>
            <td>String</td>
            <td>mobile phone number</td>
        </tr>
        <tr>
            <td>created_at</td>
            <td>DateTime</td>
            <td><em>Required</em> Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)</td>
        </tr>
        <tr>
            <td>updated_at</td>
            <td>DateTime</td>
            <td><em>Required</em> Supported formats: `2012-02-10`, `2012-10-01T17:18:40Z` (ISO 8601)</td>
        </tr>
        <tr>
            <td>puppetizable</td>
            <td>Boolean</td>
            <td>Whether Engage Digital can use this user as identity to create message. False by default</td>
        </tr>
        <tr>
            <td>gender</td>
            <td>String</td>
            <td>Accepted values are "man" or "woman"</td>
        </tr>
        <tr>
            <td>context_data</td>
            <td>Hash</td>
            <td>Data specific to the User, that will be stored in Engage Digital at the identity and identity_group level. Expect a hash having the (expected) form: {'field_name' => 'value'}. The keys must be [a-zA-Z_\-].
Example: `{"country": "Germany", "age": "34", "fruits": ["Apple", "Pear"]}`</td>
        </tr>
    </tbody>
</table>
