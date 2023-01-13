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
```