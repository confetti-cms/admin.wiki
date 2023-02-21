## FormKit

![image](https://user-images.githubusercontent.com/16726304/202295236-4ff291cc-e15d-49ed-8a4a-7ccef7bf122f.png)
https://formkit.com/inputs/select

## Example raw options auto-generate label

```php
$feature->select('shape')->options(['cycle','square'])
```

### Confetti Schema

```json
[
{
    "parent_key": "/section/intro",
    "key": "/section/intro/shape",
    "type": "select",
    "decorations": [
    {
        "type": "label",
        "data": {
            "value": "Shape"
        }
    },
    {
        "type": "default",
        "data": {
            "value": "cycle"
        }
    },
    {
        "type": "help",
        "data": {
            "value": "Type here the title intro title"
        }
    },
    {
        "type": "prefix_object",
        "data": {
            "image_url": "/object/assets/icon_shape.png"
        }
    },
    {
        "type": "suffix",
        "data": {
            "image_url": "/object/assets/icon_shape_suffix.png"
        }
    },
    {
        "type": "options",
        "data": {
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

### Confetti Schema

```json
[
{
    "parent_key": "/section/intro",
    "key": "/section/intro/shape",
    "type": "select",
    "decorations": [
    {
        "type": "options",
        "data": {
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
    }
    ]
}
]

```

## Using key pointers /-

Key pointer `/-` means; the key after this will refer to another component. This can be an object/file. In this case, they are files from directory `/logos`. That object can refer to other components of the file with another `/-`. You can find the original key in the decoration of the object component.

## Example by directory

```php
$feature->select('logo')->byDirectory('/image')
```

### Confetti Schema

```json
[
    {
        "parent_key": "/section/feature",
        "key": "/section/feature/logo/-",
        "type": "select",
        "decorations": [
        {
            "type": "byDirectory",
            "data": {
                "target": "/object/image"
            }
        }
        ]
    },
    {
        "parent_key": "/section/feature/logo/-",
        "key": "/section/feature/logo/-/logo.png",
        "type": "select",
        "decorations": [
        {
            "type": "label",
            "data": {
                "value": "Company logo"
            }
        },
        {
            "type": "original_key",
            "data": {
                "key": "/object/image/company_logo.png"
            }
        }
        ]
    }
]
```

## Example by directory with variables (template)

> GET /structure/components?key_prefix=/section/pages/page~

```php
$pages = section('pages')
$page = $page->list('page')->first()
$template = $page->select('template')->byDirectory('/templates')
@include($template, ['template', $template])
```

```blade
// Located in /templates/home.blade.php
@php ($template = on($template)->label('Homepage'))
{{ $template->text('intro') }}
```

```blade
// Located in /templates/contact.blade.php
@php ($template = on($template)->label('Contact'))
{{ $template->text('phone') }}
```

### Confetti Schema

```json
[
                {
        "parent_key": "/section/pages/page~",
        "key": "/section/pages/page~template/-",
        "type": "select",
        "decorations": [
            {
                "type": "byDirectory",
                "data": {
                    "target": "/object/templates"
                }
            }
        ]
    },
    {
        "parent_key": "/section/pages/page~template/-",
        "key": "/section/pages/page~template/-/intro",
        "type": "text",
        "decorations": [
            {
                "type": "condition",
                "data": {
                    "if": "$/section/pages/page~template/- === /object/templates/home.blade.php/-"
                }
            }
        ]
    },
    {
        "parent_key": "/section/pages/page~template/-",
        "key": "/section/pages/page~template/-/phone",
        "type": "text",
        "decorations": [
            {
                "type": "condition",
                "data": {
                    "if": "$/section/pages/page~template/- === /object/templates/contact.blade.php/-"
                }
            }
        ]
    }
]
```

To get all the options (tho show the options in select dropdown), you need to call `GET /structure/component?parent_key=/object/templates`. Response:

```json
[
    {
        "parent_key": "/object/templates",
        "key": "/object/templates/home.blade.php/-",
        "type": "object",
        "decorations": [
            {
                "type": "label",
                "data": {
                    "value": "Homepage"
                }
            }
        ]
    },
    {
        "parent_key": "/object/templates",
        "key": "/object/templates/contact.blade.php/-",
        "type": "object",
        "decorations": [
            {
                "type": "label",
                "data": {
                    "value": "Contact"
                }
            }
        ]
    }
]
```

### Content

> GET /content?key_prefix=/section/pages/page~e31dccee-5f38-4a94-bec0-d5e35568214b

```json
{
    "data": [
    {
        "key": "/section/pages/page~e31dccee-5f38-4a94-bec0-d5e35568214b/template/-",
        "component_key": "/section/pages/page~template/-",
        "value": "/object/templates/contact.blade.php"
    },
    {
        "key": "/section/pages/page~e31dccee-5f38-4a94-bec0-d5e35568214b/template/-/phone",
        "component_key": "/section/pages/page~template/-/phone",
        "value": "06-47465837"
    }
    ]
}
```

## Example by other section

💩 **Not for mvp**

![image](https://user-images.githubusercontent.com/16726304/202302233-3403f6b0-02d7-4f7b-bac2-cc38befee871.png)

Here we assume that there is another section where movies have been added with a number of stars. We only want to be
able to select films with more than 2 stars here.

```php
$employer->select('favorite_movie')->byContent('/section/movies')->where('stars', '>', 2)
```

### Confetti Schema

```json

{
    "type": "rest_v1",
    "data": {
        "endpoint": "https://api.movie-lovers.com/sections/structure/components?key_prefix=section.movies&where=stars>2"
    }
}

```

You can get all movies from an endpoint. In that endpoint it will also become clear which data you should show.
