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
    $pages = section('pages');

    $pages->buttonNew();
    // Generate a list with 3 columns for the pages overview
    $pages->list('active', 'title', 'slug')->delete()->edit();
    $pages->pagination();

    // Get current page
    $page = $pages->where('slug' , request()->slug())->first();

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

> GET /decorations?type=menu_left

```json
[
  {
    "id": 100,
    "type": "menu_left",
    "component_id": 10,
    "data": {
      "target": "self",
      "label": "Pages",
      "url": "https://admin.confetti-cms.com/page"
    }
  },
  {
    "id": 200,
    "type": "menu_left",
    "component_id": 20,
    "data": {
      "target": "self",
      "label": "Banner",
      "url": "https://admin.confetti-cms.com/banner"
    }
  },
  {
    "id": 300,
    "type": "menu_left",
    "component_id": 30,
    "data": {
      "target": "self",
      "label": "Footer",
      "url": "https://admin.confetti-cms.com/footer"
    }
  }
]
```