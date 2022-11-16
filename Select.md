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

## Example define key and label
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
            "label": "Cycle"
          },
          {
            "key": "shape2",
            "label": "Square"
          }
        ]
      }
```

## Example by file names
```php
$feature->select('logo')->fromDirectory('logos')
```

## Confetti Schema
```json
      {
        "type": "files",
        "options": [
          {
            "key": "logo-potlodenfabriek.png",
            "label": "Logo potlodenfabriek",
            "file": "https://potlodenfabriek.nl/assets/logos/logo-potlodenfabriek.png",
            "content_hash": "ph938t3w4ghp943g89pr0u2r4ghloifhg3g"
          },
          {
            "key": "logo-pennenfabriek.png",
            "label": "Logo pennenfabriek",
            "file": "https://pennenfabriek.nl/assets/logos/logo-pennenfabriek.png",
            "content_hash": "h9f43l83t0u954bdfb98hg4bgsfuhug3ghj"
          }
        ]
      }
```
You can get the file by `url` or get more information about the file with the content_hash

## Example by data

![image](https://user-images.githubusercontent.com/16726304/202302233-3403f6b0-02d7-4f7b-bac2-cc38befee871.png)

```php
$employer->select('movie')->fromSection('movies')
```

## Confetti Schema
```json
      {
        "type": "data",
        "options": [
          {
            "key": "logo-potlodenfabriek.png",
            "label": "Logo potlodenfabriek",
            "file": "https://potlodenfabriek.nl/assets/logos/logo-potlodenfabriek.png",
            "content_hash": "ph938t3w4ghp943g89pr0u2r4ghloifhg3g"
          },
          {
            "key": "logo-pennenfabriek.png",
            "label": "Logo pennenfabriek",
            "file": "https://pennenfabriek.nl/assets/logos/logo-pennenfabriek.png",
            "content_hash": "h9f43l83t0u954bdfb98hg4bgsfuhug3ghj"
          }
        ]
      }
```
You can get the file by `url` or get more information about the file with the content_hash




