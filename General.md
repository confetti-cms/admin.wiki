All admin pages will consist of 1 section. You will receive an array with components per section. The first component will consist of type local_file. This array is completed by groups that then contain other components.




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