All admin pages will consist of 1 section. You will receive an array with components per section. The first component will consist of type `section`. This array is completed by other components.

All possible keys in an object will always be present. In an array, you do not get back the objects that are not defined. For example, the object with type `help` will not be present if it is not defined.

```json
[
  {
    "parent_key": "",
    "key": "pages",
    "type": "section",
    "decorations": [
      {
        "type": "label",
        "value": "Pages"
      },
    ],
    "decorations": [],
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
    "decorations": [
      {
        "type": "label",
        "value": "Intro"
      },
    ],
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

## JSON:API
We cannot use json api by default because we want to save a file with supplied components in 1 request. This is possible in a fairly new version, but is not possible at all in libraries.
> See https://jsonapi.org/ext/atomic/