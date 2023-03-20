## Example

```blade
{{-- index.blade.php --}}
@php
    $pages = section('pages');
    $pages->button('new_page')->toKey('page~');
    // Generate a list with 3 columns for the pages overview & get the current page
    $page = $pages->list('page')->columns(['active', 'title', 'slug'])
                  ->where('slug' , request()->slug())->first();
    // Define de fields for every page
    $title = $page->text('title')->min(2)->max(300)->required();
    $page->text('slug')->regex('^[\w\-_]*$')->help('Characters, `_` or `-`')->unique()->default($title);
    $page->checkbox('active');
    $template = $page->select('template')->fromDirectory('/views/templates');
@endphp
@if($page->active)
    {{-- Include the chosen view and allow extra fields. --}}
    @include($template, ['template', $template])
@else
    @include('errors.404')
@endif
```
```blade
{{-- views/templates/home.blade.php --}}
@php ($template = on($page))
<p>{{ template->text('description') }}</p>
```

## Confetti Schema

> GET /components?id_path=/section/pages

By type menu_left you can know which menu item you have selected. Other than that you don't need it here.
`self` is a normal link
`delete` is an API endpoint with HTTP method DELETE

```json
[
  {
    "parent_key": "/section",
    "key": "/section/pages",
    "type": "section",
    "decorations": [
      {
        "type": "menu_left",
        "component_key": "/section/pages",
        "data": {
          "method": "direct",
          "label": "Pages",
          "url": "/section/pages"
        }
      },
      {
        "type": "label",
        "data": {
          "value": "Pages"
        }
      }
    ],
    "source": {
      "directory": "",
      "file": "index.blade.php",
      "line": 2,
      "from": 0,
      "to": 0
    }
  },
  {
    "parent_key": "/section/pages",
    "key": "/section/pages/add_page",
    "type": "button",
    "decorations": [
      {
      "type": "label",
      "component_key": "/section/pages/add_page",
        "data": {
          "value": "Add pages"
        }
      },
      {
        "type": "url",
        "data": {
          "target": "self",
          "value": "/section/pages/page~"
        }
      }
    ],
    "source": {
      "directory": "",
      "file": "index.blade.php",
      "line": 2,
      "from": 0,
      "to": 0
    }
  },
  {
    "parent_key": "/section/pages",
    "key": "/section/pages/page~",
    "type": "list",
    "decorations": [
      {
      "type": "columns",
      "component_key": "/section/pages/page~",
        "data": {
          "columns": [
            {
              "label": "Active",
              "key": "/section/pages/page~/active"
            },
            {
              "label": "Title",
              "key": "/section/pages/page~/title"
            },
            {
              "label": "Slug",
              "key": "/section/pages/page~/slug"
            }
          ],
          "actions": [
            {
              "type": "delete",
              "target": "remove",
              "url": "/section/pages/page~"
            },
            {
              "type": "edit",
              "target": "self",
              "url": "/section/pages/page~"
            }
          ]
        }
      }
    ],
    "source": {
      "directory": "",
      "file": "index.blade.php",
      "line": 2,
      "from": 0,
      "to": 0
    }
  },
  {
    "parent_key": "/section/pages/page~",
    "key": "/section/pages/page~/description",
    "component_key": "/section/pages/page~/description",
    "type": "text",
    "decorations": [
      {
        "type": "label",
        "data": {
          "value": "Description"
        }
      }
    ],
    "source": {
      "directory": "/views/templates",
      "file": "home.blade.php",
      "line": 1,
      "from": 1,
      "to": 34
    }
  }
]
```


### Get content

> GET /content?parent_id=/section/banner

```json
{
  "data": [
    {
      "id": "/section/pages/page~665627a8-10bd-4fce-be1c-13dc2dc671fd",
      "component_id": "/section/pages/page~665627a8-10bd-4fce-be1c-13dc2dc671fd",
      "data": {
        "title": "Home page",
        "slug": "a-long-title-that-serves-as-slug",
        "status": "published"
      }
    },
    {
      "id": "/section/pages/page~665627a8-asds-fdsa-fewe-asdfdsfjhwef",
      "component_id": "/section/pages/page~665627a8-asds-fdsa-fewe-asdfdsfjhwef",
      "data": {
        "title": "Contact page",
        "slug": "contact",
        "status": "published"
      }
    }
  ]
}
```