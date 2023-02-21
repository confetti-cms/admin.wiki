## Example (with 3 sections)

```blade
{{-- banner/banner.blade.php--}}
@section('banner')
    @php($banner = section('banner'))
    <header>
        <img src="{{ $banner->image('image') }}"/>
    </header>
@endsection

{{-- footer/footer.blade.php--}}
@section('footer')
    @php($footer = section('footer'))
    <footer>
        @foreach($footer->list('columns')->min(2)->max(3) as $column)
            <div class="item">
                <ul>
                    @foreach($column->list('rows')->min(1)->max(5) as $item)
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
    $pages = section('pages');

    $pages->button('new')->toKey('/pages/page~');
    // Generate a list with 3 columns for the pages overview & get the current page
    $page = $pages->list('page')->columns(['active', 'title', 'slug'])
                  ->where('slug' , request()->slug())->first();

    // Define de fields for every page
    $title = $page->text('title')->min(2)->max(300)->required();
    $page->text('slug')->regex('^[\w\-_]*$')->help('Characters, `_` or `-`')->unique()->default($title);
    $page->checkbox('active');
    $page->select('template')->fromDirectory('/views/templates');
@endphp
@if($page->active)
    {{-- Include the chosen view and allow extra fields. --}}
    @include($page->template, ['page', $page])
@else
    @include('errors.404')
@endif
```

## Confetti Schema

> GET /decorations?type=menu_left

🚧 Reindert; add component_key

```json
[
  {
    "type": "menu_left",
    "component_key": "/section/page",
    "data": {
      "target": "self",
      "label": "Pages",
      "url": "/section/page"
    }
  },
  {
    "type": "menu_left",
    "component_key": "/section/banner",
    "data": {
      "target": "self",
      "label": "Banner",
      "url": "/section/banner"
    }
  },
  {
    "type": "menu_left",
    "component_key": "/section/footer",
    "data": {
      "target": "self",
      "label": "Footer",
      "url": "/section/footer"
    }
  }
]
  ```