### Assignment / Deliverable
1. Convert static HTML page into dynamic Blade layouts and components
2. Use these components to render the following pages (UI only)
    1. Songs list - Displays all songs in the database
    2. Playlist - Displays songs from a playlist
    3. New Playlist - Form to create a new playlist
    4. Edit Playlist - Form to edit an existing playlist

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark:  
2. [Display Songs from Database](https://github.com/mavenik/example-app/wiki/Class-Assignment-%E2%80%90-Display-database-records) :white_check_mark: 
3. [Tableless HTML page](https://github.com/mavenik/example-app/wiki/Assignment-%E2%80%90-Tableless-HTML-page-for-Songs) :white_check_mark:
4. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Powershell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

5. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Notable concepts
1. [Blade - Official Documentation](https://laravel.com/docs/10.x/blade)
2. [Blade - Components](https://laravel.com/docs/10.x/blade#components)
    1. [Blade - Passing Data to Components](https://laravel.com/docs/10.x/blade#passing-data-to-components)
    2. [Blade - Components - Slots](https://laravel.com/docs/10.x/blade#slots)
3. [Blade - Layouts](https://laravel.com/docs/10.x/blade#building-layouts)
    1. [Blade - Layouts using components](https://laravel.com/docs/10.x/blade#layouts-using-components)
    2. [Blade - Layout Inheritance](https://laravel.com/docs/10.x/blade#layouts-using-template-inheritance)
    3. [Blade - Sections](https://laravel.com/docs/10.x/blade#defining-a-layout)
4. [Blade - Stacks](https://laravel.com/docs/10.x/blade#stacks)

### Steps

#### Create main layout and use it to render `/songs`
1. Create a main layout component

````bash
./vendor/bin/sail artisan make:component Layouts/Main
````

2. Inspect files created

````bash
git status
````

3. Open `app/View/Components/Layouts/Main.php` and check `render()` function to find its Blade view
4. Open Blade view for edit `resources/views/components/layouts/main.blade..php`
5. Copy contents of `resources/views/songs_static.blade.php` into `resources/views/components/layouts/main.blade.php`
6. Open `resources/views/songs.blade.php` for edits. Replace its contents with the following:

````php
<x-layouts.main>
</x-layouts.main>
````
7. Commit your changes

#### Move styling of main layout to a CSS file
1. Make a new directory for holding layout CSS

````bash
mkdir -p public/css/layouts
````

2. Move contents of `<style>` tag from `resources/views/components/layouts/main.blade.php` into a new file at `public/css/layouts/main.css`
3. Remove `<style>` tag from `resources/views/components/layouts/main.php` and replace it with a `<link>` tag as

````php
<link href="{{ asset('css/layouts/main.css') }}" rel="stylesheet" />
````

4. Test page on the browser. CSS should show up as before.
5. Commit your changes.

#### Customize title of `/songs` page
1. Update the `<title>` tag of `resources/views/components/layouts/main.php` to

````php
<title>{{ $title ?? "Cool Web App" }}</title>
````

2. Set a default title for Main layout by adding the following attribute in `app/View/Components/Layouts/Main.php`

````php
public string $title = "Playlist App";
````

3. Introduce another property called `$pageName`

````php
public string $pageName;
````

4. Initialize title by appending `pageName` if it is set by adding this line to the constructor

````php
public function __construct(string $pageName = '') {
  $this->pageName = $pageName;
}
````

5. Update `render()` function to set title with `pageName` if it was present

````php
if($this->pageName){
  $this->title = $this->title.' | '.$this->pageName;
}
````

5. Pass `pageName` from songs view by editing `<x-layouts.main>` tag in `resources/views/songs.blade.php` as

````php
<x-layouts.main pageName='All Songs'>
````
6. Commit your changes

#### Create a new component to render songs list
1. Create a new component called `SongsList`
2. Add a property called `$songs` for the component. Default it to an empty array. Initialize it in the constructor.
3. Open `main.blade.php`, cut the code related to songs list, paste it in `songs-list.blade.php`
4. `yield` content in `main.blade.php` as

````php
@yield('content')
````
5. Open `songs.blade.php` to render songs list in `content` section of the layout

````php
<x-layouts.main pageName="All Songs">

@section('content')
<x-songs-list :songs="$songs">
</x-songs-list>
@endsection

</x-layouts.main>
````

6. Check if `/songs` page opens as usual
7. Update `songs-list.blade.php` to render songs from database using a `@foreach` loop over `$songs`
8. Commit your changes.

#### Create a Playlist page
1. Define a new route for `/playlists/{playlistId}`. Render a blank view called `playlist` and add its corresponding blade file as `playlist.blade.php`
2. Pass all songs to this view for now
3. Extend `layouts.main` as we did for songs
4. Set page name to `Playlist - {{$playlistId}}` for now
5. Commit your changes.