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
                "type": "label",
                "value": "Page"
            },
            {
                "type": "label_plural",
                "value": "Pages"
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