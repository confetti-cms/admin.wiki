## Example

```blade
{{-- index.blade.php --}}
@php
    $pages = section('pages');
    $pages->button('add_page')->new('page');
    // Generate a list with 3 columns for the pages overview & get the current page
    $page = $pages->list('page')->columns(['active', 'title', 'slug'])->buttonDelete()->buttonEdit()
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
🚧 Todo
```blade
{{-- views/templates/home.blade.php --}}
@php ($template = on($page))
<p>{{ template->text('description') }}</p>
```

## Confetti Schema

> GET /components?key_path=section.pages

By type menu_left you can know which menu item you have selected. Other than that you don't need it here.
`self` is a normal link
`delete` is an API endpoint with HTTP method DELETE

```json
[
  {
    "parent_key": "",
    "key": "section.pages",
    "type": "section",
    "decorations": [
      {
        "type": "menu_left",
        "data": {
          "method": "direct",
          "label": "Pages",
          "url": "pages"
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
    "parent_key": "pages",
    "key": "section.pages.add_page",
    "type": "button",
    "decorations": [
      {
        "type": "label",
        "data": {
          "value": "Add pages"
        }
      },
      {
        "type": "url",
        "data": {
          "target": "self",
          "value": "pages.page#"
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
    "parent_key": "pages",
    "key": "section.pages.page#",
    "type": "list",
    "decorations": [
      {
        "type": "columns",
        "data": {
          "columns": [
            {
              "label": "Active",
              "key": "pages.page#.active"
            },
            {
              "label": "Title",
              "key": "pages.page#.title"
            },
            {
              "label": "Slug",
              "key": "pages.page#.slug"
            }
          ],
          "actions": [
            {
              "type": "delete",
              "target": "remove",
              "url": "pages.page#"
            },
            {
              "type": "edit",
              "target": "self",
              "url": "pages.page#"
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
    "parent_key": "pages.page#",
    "key": "pages.page#.description",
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
