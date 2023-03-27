## FormKit

![image](https://user-images.githubusercontent.com/16726304/202292003-c6079e90-4078-4aef-b358-db415c9d0303.png)


https://formkit.com/inputs/text

## Example

```php
$intro->text('title')->min(10)->max(100)->prefix(':/object/icons/h1.svg:')
```

> The opening : end closing : are used to identify the value as a path to an object. For now, the object can be an icon or an image. To not use the double ::, you can prefix it with raw text. It is up to the frontend to parse the prefix.

## Confetti Schema

**Get one component**
`GET /structure/components?key=/section/intro/title`

**Get the components with a specific parent key**
`GET /structure/components?parent_key=/section/intro`

**Get the components with prefixed with this key**
`GET /structure/components?key_path=/section/intro`

```json
[
  {
    "parent_key": "/section/intro",
    "key": "/section/intro/title",
    "type": "text",
    "decorations": [
      {
        "type": "label",
        "data": {
          "value": "Title of the intro"
        }
      },
      {
        "type": "placeholder",
        "data": {
          "value": "Design your website"
        }
      },
      {
        "type": "default",
        "data": {
          "value": "Home"
        }
      },
      {
        "type": "help",
        "data": {
          "value": "Type here the title intro title"
        }
      },
      {
        "type": "required",
        "data": {
          "value": true
        }
      },
      {
        "type": "minlength",
        "data": {
          "value": 10
        }
      },
      {
        "type": "maxlength",
        "data": {
          "value": 100
        }
      },
      {
        "type": "prefix",
        "data": {
          "value": ":/object/icons/h1.svg:"
        }
      }
    ],
    "source": {
      "directory": "views",
      "file": "home.blade.php",
      "line": 43,
      "from": 27,
      "to": 34
    }
  }
]

```

## Save content

> PATCH /contents

```json
{
  "data": [
    {
      "id": "/section/intro/title",
      "value": "Intro Title"
    }    
  ]
}
```

## Fetch all content of intro

> GET /contents?id_path=/section/intro
> to get all values from intro and deeper

```json
{
  "data": [
    {
      "id": "/section/intro/title",
      "component_id": "/section/intro/title",
      "value": "Intro Title"
    },
    {
      "id": "/section/intro/group1/other_key",
      "component_id": "/section/intro/group1/other_key",
      "value": "Other value"
    }
  ]
}
```

## Get exact content by id

> GET /contents?id=/section/intro/title
> to get all values from intro without nested values like multiple or groups

```json
{
  "data": [
    {
      "id": "/section/intro/title",
      "component_id": "/section/intro/title",
      "value": "Intro Title"
    }
  ]
}
```
