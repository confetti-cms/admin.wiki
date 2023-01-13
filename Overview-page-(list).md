## Example (with 3 sections)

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
    $page->text('slug')->urlFriendly()->unique()->default($title);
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
          "url": "https://admin.confetti-cms.com/page"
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
          "value": "https://admin.confetti-cms.com/page/{self_generated_uuid}"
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
    "key": "pages.list",
    "type": "list",
    "decorations": [
      {
        "type": "columns",
        "data": {
          "columns": [
            {
              "label": "Active",
              "key": "pages.page.active"
            },
            {
              "label": "Title",
              "key": "pages.page.title"
            },
            {
              "label": "Slug",
              "key": "pages.page.slug"
            }
          ],
          "actions": [
            {
              "type": "delete",
              "url": "todo"
            },
            {
              "type": "edit",
              "url": "todo"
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
        "type": "??",
        "data": {}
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