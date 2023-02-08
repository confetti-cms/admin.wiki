## Example

```blade
{{-- index.blade.php --}}
@php
    $pages = section('pages');

    $pages->button()->new();
    // Generate a list with 3 columns for the pages overview
    $pages->list('page')->columns('active', 'title', 'slug')->delete()->edit();
    $pages->pagination();

    // Get current page
    $page = $pages->toOne('page')->where('slug' , request()->slug())->first();

    // Define de fields for every page
    $title = $page->text('title')->min(2)->max(300)->required();
    $page->text('slug')->regex('^[\w\-_]*$')->help('Characters, _ or -')->unique()->default($title);
    $page->checkbox('active');
    $page->select('template')->fromDirectory('views.templates');
@endphp
@if($page->active)
    {{-- Include the chosen view and allow extra fields. --}}
    @include($page->template, ['page', $page])
@else
    @include('errors.404')
@endif
```

## Confetti Schema

> GET /components?key_prefix=pages

Door type menu_left kan je weten welke menu item je hebt geselecteerd. Verder heb je die hier niet nodig.
`self` is een normal link
`delete` is een API endpoint met HTTP method DELETE

```json
[
  {
    "parent_key": "",
    "key": "pages",
    "type": "section",
    "decorations": [
      {
        "type": "menu_left",
        "data": {
          "method": "direct",
          "label": "Pages",
          "url": "https://admin.confetti-cms.com/pages"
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
    "key": "pages.button_new",
    "type": "button",
    "decorations": [
      {
        "type": "label",
        "data": {
          "value": "Add pages"
        }
      },
      {
        "type": "style",
        "data": {
          "value": "primary"
        }
      },
      {
        "type": "url",
        "data": {
          "target": "self",
          "value": "https://admin.confetti-cms.com/pages/123e4567-e89b-12d3-a456-426614174000"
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
    "key": "pages.page#",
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
              "url": "https://admin.confetti-cms.com/pages/123e4567-e89b-12d3-a456-426614174000"
            },
            {
              "type": "edit",
              "target": "self",
              "url": "https://admin.confetti-cms.com/pages/123e4567-e89b-12d3-a456-426614174000"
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
    "parent_key": "pages",
    "key": "pages.pagination",
    "type": "pagination",
    "decorations": [
      {
        "type": "page",
        "data": [
          {
            "index": 1,
            "label": "1",
            "url": "https://admin.confetti-cms.com/pages?page=1"
          },
          {
            "index": 2,
            "label": "2",
            "url":  "https://admin.confetti-cms.com/pages?page=2"
          }
        ]
      }
    ],
    "source": {
      "directory": "",
      "file": "index.blade.php",
      "line": 2,
      "from": 0,
      "to": 0
    }
  }
]
```