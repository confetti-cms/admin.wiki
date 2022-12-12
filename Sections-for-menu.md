## Example (with 3 sections)

```blade
{{-- menu/menu.blade.php--}}
@section('menu')
    @php($menu = section('menu')->positionBelow('page'))
    <header>
        @foreach($menu->multiple('columns')->min(2)->max(3) as $column)
            <div class="item">
                <ul>
                    @foreach($column->multiple('rows')->min(1)->max(5) as $item)
                        @php($link = $item->select('link_to')->fromSection('page'))
                        <li><a href="{{ $link->slug }}">{{ $link->title }}</a></li>
                    @endforeach
                </ul>
            </div>
        @endforeach
    </header>
@endsection

{{-- footer/footer.blade.php--}}
@section('footer')
    @php($footer = section('footer')->positionBelow('menu'))
    <footer>
        @foreach($footer->multiple('columns')->min(2)->max(3) as $column)
            <div class="item">
                <ul>
                    @foreach($column->multiple('rows')->min(1)->max(5) as $item)
                        @php($link = $item->select('link_to')->fromSection('page'))
                        <li><a href="{{ $link->slug }}">{{ $link->title }}</a></li>
                    @endforeach
                </ul>
            </div>
        @endforeach
    </footer>
@endsection

{{-- index.blade.php --}}
@php
    $page = section('page')
        // Generate a list with 3 columns for the pages overview
        ->list('active', 'title', 'slug')
        // Get current page
        ->where('slug' , request()->slug())
        ->first();

    // Define de fields for every page
    $title = $page->text('title')->min(2)->max(300)->required();
    $page->text('slug')->urlFriendly()->unique()->default($title);
    $page->checkbox('active');
    $page->select('template')->fromDirectory('views.templates');
@endphp
@if($page && $page->active)
    {{-- Include the chosen view and allow extra fields. --}}
    @include($page->template, ['page', $page])
@else
    @include('errors.404')
@endif
```

## Confetti Schema

> GET /components?type=section

```json
[
    {
        "parent_key": "",
        "key": "page",
        "type": "section",
        "decorations": [
            {
                "type": "menu_left",
                "method": "direct",
                "label": "Pages",
                "url": "https://admin.confetti-cms.com/page"
            },
            {
                "type": "label",
                "value": "Pages"
            },
            {
                "type": "primary_action",
                "method": "redirect",
                "label": "Add page",
                "url": "https://admin.confetti-cms.com/page/{self_generated_uuid}"
            },
            {
                "type": "bulk_action",
                "method": "delete",
                "label": "Delete selected pages",
                "url": "https://api.confetti-cms.com/page/[uuid]"
            },
            {
                "type": "list",
                "columns": [
                    {
                        "key": "page.active",
                        "label": "Active"
                    },
                    {
                        "key": "page.title",
                        "label": "Title"
                    },
                    {
                        "key": "page.slug",
                        "label": "Slug"
                    }
                ]
            },
            {
                "type": "row_actions",
                "actions": [
                    {
                        "type": "remove",
                        "method": "delete",
                        "url": "https://api.confetti-cms.com/page/{page.uuid}",
                        "label": "Remove page",
                        "icon": "https://assets.confetti-cms.com/icons/remove.svg"
                    },
                    {
                        "type": "edit",
                        "method": "direct",
                        "url": "https://admin.confetti-cms.com/page/{page.uuid}",
                        "label": "Edit page",
                        "icon": "https://assets.confetti-cms.com/icons/edit.svg"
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
    },
    {
        "parent_key": "",
        "key": "menu",
        "type": "section",
        "decorations": [
            {
                "type": "label",
                "value": "Menu"
            },
            {
                "type": "menu_left",
                "method": "direct",
                "label": "Menu",
                "url": "https://admin.confetti-cms.com/menu",
                "icon": "https://assets.confetti-cms.com/icons/hamburger.svg"
            }
        ],
        "source": {
            "directory": "menu",
            "file": "menu.blade.php",
            "line": 2,
            "from": 0,
            "to": 0
        }
    },
    {
        "parent_key": "",
        "key": "footer",
        "type": "section",
        "decorations": [
            {
                "type": "label",
                "value": "Footer"
            },
            {
                "type": "menu_left",
                "method": "direct",
                "label": "Footer",
                "url": "https://admin.confetti-cms.com/footer",
                "icon": "https://assets.confetti-cms.com/icons/horizontal_lines.svg"
            }
        ],
        "source": {
            "directory": "footer",
            "file": "footer.blade.php",
            "line": 2,
            "from": 0,
            "to": 0
        }
    }
]
```