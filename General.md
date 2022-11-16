All admin pages will consist of 1 section. You will receive an array with components per section. The first component will consist of type section. This array is completed by other components.

All possible keys in an object will always be present. In an array, you do not get back the objects that are not defined. For example, the object with type `required` will not be present if it is not defined.

```json
[
  {
    "parent_key": "",
    "key": "pages",
    "label": "Pages",
    "type": "section",
    "source": {
      "directory": "views",
      "file": "home.blade.php",
      "line": 43,
      "from": 27,
      "to": 34
    }
  },
  {
    "parent_key": "pages",
    "key": "pages.intro",
    "type": "group",
    "label": "Intro",
    "source": {
      "directory": "views",
      "file": "home.blade.php",
      "line": 43,
      "from": 27,
      "to": 34
    }
  },
  {
    "parent_key": "pages.intro.intro",
    "key": "intro.shape",
    "type": "select",
    "decorations": [
      {
        "type": "label",
        "value": "Shape"
      },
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