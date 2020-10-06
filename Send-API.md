# Modus operandi

The Send API allows you to send contents instantly to Engage Digital. It's purpose is to build a near realtime API when the third party to be connected can support it. This API is optional and is a way to mitigate the slow import (~2 min) of the [[polling approach|polling]].

## Requirements

To use the send API, you must define what actions can be processed by Engage Digital. Use the [[polling method|polling]] to define them in response of the `implementation.info` action (more informations [[here|polling]]).

As the Polling method, the send API allows you to implement actions progressively.

## Workflow

- Each time that we receive a call to the `/realtime/sdk/:source_id` endpoint we will look at the content of your query to determine that it's well prepared.
- The `source_id` url parameter must be filled with the Engage Digital source id that you target.
- For security reasons, the request body must always be signed as described [[here|Request-Response]].
- The request body must be [JSON][json] encoded and look like this:

```json
{
  "action": "messages.create",
  "params": {
    "id": "890",
    "actions": ["reply", "show", "list"],
    "author": {
      "id": "666",
      "created_at": "07/11/2019",
      "screenname": "John Doe"
    },
    "body": "Awesome post !",
    "format": "text",
    "thread_id": "42"
  }
}
```

- `action` and `params` keys are mandatory.
- `action` key defines the action that you want to perform on which resource type.
- `params` key content depends to the action and resource type.
- If the request runs smoothly, the response should be a HTTP 200 with `ok` as body. Otherwise consult the [Errors](#errors) section.

# Actions details

This section lists the parameters you must send for all actions and specifies what we return in the response.

Although we don't show it here for brevity reasons, don't forget that all requests and responses must be signed and that you need to send a 2xx HTTP status code for it be considered successful.

## Errors

<table>
    <thead>
        <tr>
            <th>Value</th>
            <th>HTTP Code</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
            <tr>
            <td>Bad request</td>
            <td>400</td>
            <td>The body is not json formatted or malformed.</td>
        </tr>
        <tr>
            <td>Invalid request format</td>
            <td>400</td>
            <td>The request is malformed, a mandatory field is probably missing.</td>
        </tr>
        <tr>
            <td>Invalid request size (max: 20971520 bytes)</td>
            <td>413</td>
            <td>The request body exceeds the limit of 20 megabytes, please limit the data submitted</td>
        </tr>
        <tr>
            <td>Source not found</td>
            <td>422</td>
            <td>The source_id does not exist in Engage Digital.</td>
        </tr>
        <tr>
            <td>Invalid signature</td>
            <td>422</td>
            <td>The signature header is invalid, don't forget to sign (cf [[Request-Response]]) your body request.</td>
        </tr>
        <tr>
            <td>Invalid action</td>
            <td>422</td>
            <td>The action that you provided is invalid or not implemented in Send API.</td>
        </tr>
        <tr>
            <td>Invalid resource format</td>
            <td>422</td>
            <td>A required field is missing in the params object that you provided.</td>
        </tr>
        <tr>
            <td>Source doesn't support structured contents</td>
            <td>422</td>
            <td>The 'view.messaging' option is not implemented. [[Structured contents]]</td>
        </tr>
        <tr>
            <td>type is required for structured contents</td>
            <td>422</td>
            <td>A structured contents type is missing. [[Structured contents]]</td>
        </tr>
        <tr>
            <td>Source doesn't support this type of structured content</td>
            <td>422</td>
            <td>A structured contents type is not supported by source. [[Structured contents]]</td>
        </tr>
        <tr>
            <td>structured_content: "attribute_name" must not be empty</td>
            <td>422</td>
            <td>A mandatort contents attribute is missing. [[Structured contents]]</td>
        </tr>
        <tr>
            <td>the author must be puppetizable</td>
            <td>422</td>
            <td>The author is used for structured contents creation must be puppetizable. [[Structured contents]]</td>
        </tr>
    </tbody>
</table>

## Supported actions

<table>
    <thead>
        <tr>
            <th>Resource</th>
            <th>Actions</th>
        </tr>
    </thead>
    <tbody>
            <tr>
            <td>Messages</td>
            <td>create</td>
        </tr>
        <tr>
            <td>Private messages</td>
            <td>create</td>
        </tr>
        <tr>
            <td>Threads</td>
            <td>create</td>
        </tr>
        <tr>
            <td>Users</td>
            <td>create</td>
        </tr>
    </tbody>
</table>

## Create

_Request_

```json
{
  "action": "messages.create",
  "params": {
    "id": "890",
    "author": {
      "id": "666",
      "created_at": "06/11/2017",
      "screenname": "John Doe"
    },
    "body": "Awesome post !",
    "thread_id": "42"
  }
}
```

_Response_

```json
ok
```

## Rate limits

There is no particular limit for the time being.

## Complete examples

### Example php code

```php
<?php

function sign_string($str) {
    $secret = '56e79ea426735090665b1c107c757d6d3a692c061335e4728899af27f215edf3'; // source access_token
    return hash_hmac('sha512', $str, $secret);
}

$content = [
  'action' => 'messages.create',
	'params' => [
  	'id' => '890',
		'author' => [
			'id' => '42',
			'created_at' => '06/11/2017',
			'screenname' => 'Alice'
			],
		'body' => 'Nice post!',
		'thread_id' => '888'
	]
];

$body = json_encode($content);
$signature = sign_string($body);
$source_id = '8da592bc6fcf8bae41b2';

$session = curl_init("https://yourdomain.engagement.dimelo.com/realtime/sdk/{$source_id}");
curl_setopt($session, CURLOPT_HTTPHEADER, ["X-SMCCSDK-SIGNATURE: {$signature}" ]);
curl_setopt($session, CURLOPT_POST, true);
curl_setopt($session, CURLOPT_POSTFIELDS, $body);
curl_setopt($session, CURLOPT_RETURNTRANSFER, true);

$response = curl_exec($session);
$http_code = curl_getinfo($session, CURLINFO_HTTP_CODE);

echo "{$http_code}: {$response}\n";

?>
```

### Example ruby code

```ruby
require 'faraday'
require 'openssl'
require 'json'

body = {
  action: "messages.create",
  params: {
    id: "890",
    author: {
      id: "42",
      created_at: "06/11/2017",
      screenname: "Alice"
    },
    body: "Nice post !",
    thread_id: "888"
  }
}.to_json


access_token = '56e79ea426735090665b1c107c757d6d3a692c061335e4728899af27f215edf3' # source access_token
signature = OpenSSL::HMAC.hexdigest(OpenSSL::Digest::SHA512.new, access_token, body)
source_id = '8da592bc6fcf8bae41b2' # source id
url = "https://yourdomain.engagement.dimelo.com/realtime/sdk/#{source_id}"

response = Faraday.new(url: url).post do |req|
  req.body = body
  req.headers['X-SMCCSDK-SIGNATURE'] = signature
end

puts "#{response.status}: #{response.body}"
```

[json]: https://en.wikipedia.org/wiki/JSON
[hmac]: http://en.wikipedia.org/wiki/HMAC
[sha_512]: http://en.wikipedia.org/wiki/SHA-2
