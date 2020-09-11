# Prerequisites
* In order to enable structured contents support '[view.messaging](https://github.com/ringcentral/engage-digital-source-sdk/wiki/Options#viewmessaging)' option must be implemented. 
* An author used for structured content creation must be marked as a "puppet" identity and configured as a controlled identity in Engage Digital. More details about [Users](https://github.com/ringcentral/engage-digital-source-sdk/wiki/Users) object.

# Actions
The following actions are supported by messages / private messages contains structured content:
1. The messages: create / publish / unpublish / delete.
2. The private messages: create / delete.

# Types of structured contents

|  Type | Description |
| --- | --- |
| select | This structured content provides a list from which the customer can pick some elements. |
| rich_link | This structured content allows to decorate a link with an image, title and subtitle. |
| template | This structured content provides some buttons associated with a message. |
| carousel | This structured content allows to group multiple templates in the same message. |

# Create a select structured content

## structured_content

|Property|Type|Description
| --- | --- |--- |
|type|String|Type of the structured content. Must be “select”.|
|items|Array|An array of items representing the options presented to the customer. A maximum of 13 items is supported.|


### items

|Property|Type|Description|
| --- | --- |--- |
|title|String|The title of the item. Limited to 80 characters.
|payload|String|**Optional**. Payload that will be returned with the structured response. Limited to 1000 characters.

## Example payload format

```
{
  "body": "What do you wish?",
  "structured_content": {
    "type": "select",
    "items": [
      {
        "title": "Option 1",
        "payload": "first_option"
      },
      {
        "title": "Option 2",
        "payload": "second_option"
      },
      {
        "title": "Option 3"
      }
    ]
  }
}
```

# Create a rich link structured content

## structured_content

|Property|Type|Description|
| --- | --- |--- |
|type|String|Type of the structured content. Must be “rich_link”.
|url|String|Url of the rich link. Limited to 2048 characters. Should only have http and https schemes.
|url_fallback|String|**Optional**. Fallback in case the url is invalid. Limited to 2048 characters. Only http and https schemes.
|url_text|String|**Optional**. Text that will be displayed instead of the hostname of the URL. Limited to 80 characters.
|title |String|Title of the rich link. Limited to 350 characters.|
|subtitle|String|**Optional**. Subtitle of the rich link. Limited to 1000 characters.|
|attachment_url|String|**Optional**. Link to attachment is used to decorate the template with an image. Should be jpg, jpeg or png. Should be less than 5MB.|
|attachment_fallback_url|String|**Optional**. Fallback in case the attachment related to the attachment_id doesn’t meet the source requirements. Only jpg, jpeg, png formats. Maximum size of 5 MB|


## Example payload format

```
{
  "structured_content": {
    "type": "rich_link",
    "attachment_url": "https://www.ringcentral.com/images/logo.jpg",
    "title": "Ringcentral, Inc.",
    "subtitle": "Cloud Business Communications",
    "url": "github://github.com/ringcentral",
    "url_text": "Github"
  }
}
```

# Create a template structured content
## structured_content
|Property|Type|Description|
| --- | --- |--- |
|type|String|Type of the structured content. Must be “template”.|
|title |String|Title of the template. Limited to 350 characters.|
|subtitle|String|**Optional**. Subtitle of the template. Limited to 1000 characters.|
|url|String|**Optional**. Allows to redirect to this url when clicking on the image or message of the template. Limited to 2048 characters. Should only have http and https schemes.|
|url_fallback|String|**Optional**. Fallback in case the url is invalid. Limited to 2048 characters. Only http and https schemes.
|url_text|String|**Optional**. Text that will be displayed instead of the hostname of the url. Limited to 80 characters.|
|attachment_url|String|**Optional**. Link to attachment is used to decorate the template with an image. Should be jpg, jpeg or png. Should be less than 5MB.|
|attachment_fallback_url|String|**Optional**. Fallback in case the attachment related to the attachment_id doesn’t meet the source requirements. Only jpg, jpeg, png formats. Maximum size of 5 MB|
|items|Array|List of items representing the buttons presented to the customer. A maximum of 4 items is supported.|


### items

|Property|Type|Description|
| --- | --- |--- |
|type|String|The type of the button. Can be url or reply.
|title|String|The title of the item. Limited to 80 characters.
|payload|String|**Optional when the type is “reply”. Ignored when the type is “url”.** Payload that will be returned with the structured response. Limited to 1000 characters.
|url|String|**Required when the type is “url”. Ignored when the type is “reply”.** Url to which the user will be redirected to when clicking on the item. Limited to 2048 characters. Should only have http and https schemes.|
|url_fallback|String|**Optional**. Fallback in case the url is invalid. Limited to 2048 characters. Only http and https schemes.

## Example payload format

```

{
  "structured_content": {
    "type": "template",
    "attachment_url": "https://www.ringcentral.com/images/logo.jpg",
    "title": "Ringcentral, Inc.",
    "subtitle": "Cloud Business Communications.",
    "url": "github://github.com/ringcentral",
    "url_text": "Github",
    "items": [
      { "title": "Go to website", "type": "url", "url": "github://github.com/ringcentral" },
      { "title": "Ok", "type": "reply" },
      { "title”: "Give me more", "type": "reply", "payload": "more" }
    ]
  }
}
```

# Create a carousel structured content
## structured_content
|Property|Type|Description|
| --- | --- |--- |
|type|String|Type of the structured content. Must be “carousel”.|
|items|Array|List of items representing the templates presented to the customer. A maximum of 10 items is supported.|

### structured_content.items

|Property|Type|Description|
| --- | --- |--- |
|title |String|Title of the template. Limited to 350 characters.|
|subtitle|String|**Optional**. Subtitle of the template. Limited to 1000 characters.|
|url|String|**Optional**. Allows to redirect to this url when clicking on the image or message of the template. Limited to 2048 characters.  Should only have http and https schemes.|
|url_fallback|String|**Optional**. Fallback in case the url is invalid. Limited to 2048 characters. Only http and https schemes.
|url_text|String|**Optional**. Text that will be displayed instead of the hostname of the url. This field is only displayed if the url field is present. Limited to 80 characters.|
|attachment_url|String|**Optional**. Link to attachment is used to decorate the template with an image. Should be jpg, jpeg or png. Should be less than 5MB.|
|attachment_fallback_url|String|**Optional**. Fallback in case the attachment related to the attachment_id doesn’t meet the source requirements. Only jpg, jpeg, png formats. Maximum size of 5 MB|
|items|Array|List of items representing the buttons presented to the customer. A maximum of 4 items is supported.|

### items.items

|Property|Type|Description|
| --- | --- |--- |
|type|String|The type of the button. Can be url or reply.|
|title|String|The title of the item. Limited to 80 characters.|
|payload|String|**Optional when the type is “reply”. Ignored when the type is “url”.** Payload that will be returned with the structured response. Limited to 1000 characters.|
|url|String|**Required when the type is “url”. Ignored when the type is “reply”.** Url to which the user will be redirected to when clicking on the item. Limited to 2048 characters. Should only have http and https schemes.|
|url_fallback|String|**Optional**. Fallback in case the url is invalid. Limited to 2048 characters. Only http and https schemes.

## Example payload format

```
{
  "structured_content": {
    "type":"carousel",
    "items": [
      {
        "attachment_url": "https://www.ringcentral.com/images/logo.jpg",
        "title":"Ringcentral, Inc.",
        "subtitle":"Cloud Business Communications.",
        "items": [
          {
            "title":"Go to website",
            "type":"url",
            "url": "github://github.com/ringcentral",
          },
          {
            "title":"Ok",
            "type":"reply"
          },
          {
            "title":"Give me more",
            "type":"reply",
            "payload":"more"
          }
        ]
      },
      {
        "attachment_url": "https://www.ringcentral.com/images/logo.jpg",
        "title":"Ringcentral, Inc.",
        "url": "github://github.com/ringcentral",
        "url_text":"Github",
        "items": [
          {
            "title":"Go to website",
            "type":"url",
            "url":"https://github.com/ringcentral"
          },
          {
            "title":"Ok",
            "type":"reply"
          },
          {
            "title":"Give me more",
            "type":"reply",
            "payload":"more"
          }
        ]
      }
    ]
  }
}
```