## FormKit
![image](https://user-images.githubusercontent.com/16726304/202295236-4ff291cc-e15d-49ed-8a4a-7ccef7bf122f.png)
https://formkit.com/inputs/select

## Example raw options auto-generate label
```php
$feature->select('shape')->options(['cycle','square'])
```

## Confetti Schema
```json
[
  {
    "parent_key": "intro",
    "key": "intro.shape",
    "type": "select",
    "decorations": [
      {
        "type": "label",
        "value": "Shape"
      },
      {
        "type": "placeholder",
        "value": "Shape"
      },
      {
        "type": "default",
        "value": "cycle"
      },
      {
        "type": "help",
        "value": "Type here the title intro title"
      },
      {
        "type": "prefix",
        "image_url": "https://confetti-cms.com/assets/icon_shape.png"
      },
      {
        "type": "suffix",
        "image_url": "https://confetti-cms.com/assets/icon_shape_suffix.png"
      },
      {
        "type": "options",
        "options": [
          {
            "key": "cycle",
            "label": "Cycle"
          },
          {
            "key": "square",
            "label": "Square"
          }
        ]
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

## Example raw options
```php
$feature->select('shape')->options(['shape1' => 'Cycle', 'shape2' => 'Square'])
```

## Confetti Schema
```json
      {
        "type": "options",
        "options": [
          {
            "key": "shape1",
            "value": "Cycle"
          },
          {
            "key": "shape2",
            "value": "Square"
          }
        ]
      }
```
