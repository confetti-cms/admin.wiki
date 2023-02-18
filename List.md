![image](https://user-images.githubusercontent.com/16726304/207101861-4519b673-c756-4ea1-8723-1287c8b9c6a9.png)

## FormKit
https://formkit.com/inputs/repeater

## Using UUID and \#

You have 2 different keys:
**Component key** example:
`footer.socials#.url`

**Content key** example:
`footer.socials#e31dccee-5f38-4a94-bec0-d5e35568214b.url`

Component keys are there to receive the input fields and the content keys to store specific values. We use the `#` when an UUID is necessary to store a value.

> I have to use something like a `#` because otherwise it is difficult to replace `footer.socials#e31dccee-5f38-4a94-bec0-d5e35568214b.url` with `footer_menu.socials#e31dccee-5f38-4a94-bec0-d5e35568214b.url` if a component key has been modified in the blade files.

## Example

```blade
@section('footer')
    @php($footer = section('footer')->label('Footer'))
    <footer>
        <div class="container">
            <h3>{{ $column->text('title') }}</h3>
            @foreach($footer->list('socials')->min(2)->max(7) as $button)
                <a href="{{ $button->url('url') }}">
                    <img src="{{ $button->image('icon') }}">
                </a>
            @endforeach
        </div>
    </footer>
@endsection
```

## Confetti Schema
```json
[
    {
        "parent_key": "",
        "key": "section.footer",
        "type": "section",
        "decorations": [
            {
                "type": "label",
                "data": {
                    "value": "Footer",
                }
            }
        ],
        "source": {
            "directory": "views",
            "file": "home.blade.php",
            "line": 0,
            "from": 0,
            "to": 0
        }
    },
    {
        "parent_key": "footer",
        "key": "section.footer.title",
        "type": "text",
        "decorations": [
            {
                "type": "label",
                "data": {
                    "value": "Title"
                }
            }
        ],
        "source": {
            "directory": "views",
            "file": "home.blade.php",
            "line": 5,
            "from": 9,
            "to": 34
        }
    },
    {
        "parent_key": "footer",
        "key": "section.footer.socials#",
        "type": "list",
        "decorations": [
            {
                "type": "label",
                "data": {
                    "value": "Socials"
                }
            },
            {
                "type": "min",
                "data": {
                    "value": "2"
                }
            },
            {
                "type": "max",
                "data": {
                    "value": "7"
                }
            }
        ],
        "source": {
            "directory": "views",
            "file": "home.blade.php",
            "line": 6,
            "from": 11,
            "to": 70
        }
    },
    {
        "parent_key": "footer.socials#",
        "key": "section.footer.socials#.url",
        "type": "url",
        "decorations": [
            {
                "type": "label",
                "data": {
                    "value": "Url"
                }
            }
        ],
        "source": {
            "directory": "views",
            "file": "home.blade.php",
            "line": 7,
            "from": 15,
            "to": 55
        }
    },
    {
        "parent_key": "footer.socials#",
        "key": "section.footer.socials#.icon",
        "type": "image",
        "decorations": [
            {
                "type": "label",
                "data": {
                    "value": "Icon"
                }
            }
        ],
        "source": {
            "directory": "views",
            "file": "home.blade.php",
            "line": 8,
            "from": 19,
            "to": 65
        }
    }
]
```

## Get Content:
```json
{
    "data": [
        {
            "key": "section.footer.title",
            "component_key": "section.footer.title",
            "value": "Follow us on social media"
        },
        {
            "key": "section.footer.socials#e31dccee-5f38-4a94-bec0-d5e35568214b.url",
            "component_key": "section.footer.socials#.url",
            "value": "https://facebook.com/bart-is-cool"
        },
        {
            "key": "section.footer.socials#e31dccee-5f38-4a94-bec0-d5e35568214b.image",
            "component_key": "section.footer.socials#.icon",
            "value": "/object/images/icons/facebook.svg"
        },
        {
            "key": "section.footer.socials#e31dccee-5f38-4a94-bec0-d5e35568214b.image",
            "component_key": "section.footer.socials#.icon.title",
            "value": "Facebook"
        },
        {
            "key": "section.footer.socials#665627a8-10bd-4fce-be1c-13dc2dc671fd.url",
            "component_key": "section.footer.socials#.url",
            "value": "https://instagram.com/bart-is-cool"
        },
        {
            "key": "section.footer.socials#665627a8-10bd-4fce-be1c-13dc2dc671fd.image",
            "component_key": "section.footer.socials#.icon",
            "value": "/object/images/icons/instagram.svg"
        },
        {
            "key": "section.footer.socials#665627a8-10bd-4fce-be1c-13dc2dc671fd.image",
            "component_key": "section.footer.socials#.icon.title",
            "value": "Instagram"
        }
    ]
}
```