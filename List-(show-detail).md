![image](https://user-images.githubusercontent.com/16726304/207101861-4519b673-c756-4ea1-8723-1287c8b9c6a9.png)

## FormKit
https://formkit.com/inputs/repeater

## Using UUID and ~

You have 2 different keys:
**Component key** example:
`/section/footer/socials~/url`

**Content key** example:
`/section/socials~e31dccee-5f38-4a94-bec0-d5e35568214b/url`

Component keys are there to receive the input fields and the content keys to store specific values. We use the `~` when a UUID is necessary to store a value.

> I have to use something like a `~` because otherwise it is difficult to replace `/section/footer/socials~e31dccee-5f38-4a94-bec0-d5e35568214b/url` with `/section/footer_menu/socials~e31dccee-5f38-4a94-bec0-d5e35568214b/url` if a component key (footer) has been modified in the blade files.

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
    "key": "/section/footer",
    "parent_key": "",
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
    "key": "/section/footer/title",
    "parent_key": "footer",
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
    "key": "/section/footer/socials~",
    "parent_key": "footer",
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
    "key": "/section/footer/socials~/url",
    "parent_key": "footer/socials~",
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
    "key": "/section/footer/socials~/icon",
    "parent_key": "footer/socials~",
    "type": "byDirectory",
    "decorations": [
    {
        "type": "directory",
        "data": {
            "target": "/objects/icons"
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

## Get Content
```json
{
  "data": [
    {
      "id": "/section/footer",
      "component_key": "/section/footer",
      "data": {
        "title": "Follow us on social media"
      }
    },
    {
      "id": "/section/footer/socials~e31dccee-5f38-4a94-bec0-d5e35568214b",
      "component_key": "/section/footer/socials~",
      "data": {
        "url": "https://www.facebook.com/cool-bart",
        "icon": "/object/icons/facebook.svg"
      }
    },
    {
      "id": "/section/footer/socials~e31dccee-asdf-fwes-avds-hufdsahflewhf",
      "component_key": "/section/footer/socials~",
      "data": {
        "url": "https://www.twitter.com/cool-bart",
        "icon": "/object/icons/twitter.svg"
      }
    }
  ]
}
```
