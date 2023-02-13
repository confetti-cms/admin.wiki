## FormKit
![image](https://user-images.githubusercontent.com/16726304/202292003-c6079e90-4078-4aef-b358-db415c9d0303.png)
https://formkit.com/inputs/text

## Example
```php
$intro->text('title')->min(10)->max(100)->prefixImage('icon_title.png')
```

## Confetti Schema
```json
[
  ...

  {
    "parent_key": "intro",
    "key": "section.intro.title",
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
        "type": "minlength_apply",
        "data": {
          "value": true
        }
      },
      {
        "type": "maxlength",
        "data": {
          "value": 100
        }
      },
      {
        "type": "maxlength_apply",
        "data": {
          "value": true
        }
      },
      {
        "type": "prefix",
        "image_url": "https://confetti-cms.com/assets/icon_title.png"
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
