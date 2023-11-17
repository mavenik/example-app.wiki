### Assignment / Deliverable
1. Make a test case to find `/songs` feature
2. Add a new route at `/songs` to your Laravel app to make tests pass
3. Use `Song` class to populate a list of songs on a static HTML page
2. Push it to your repository (Total 1 commit)

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark: 
2. [OOP in PHP](https://github.com/mavenik/example-app/wiki/OOP-with-PHP) :white_check_mark: 
3. [PSR4](https://github.com/mavenik/example-app/wiki/Class-Assignment-%E2%80%90-PSR4) :white_check_mark: 
4. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Powershell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

5. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Steps
1. Create a new test case called `SongsTest`

        ./vendor/bin/sail artisan make:test SongsTest

2. This will create a new file at `tests/Feature/SongsTest.php`. Open it for editing.
3. Add a new test scenario to check if `/songs` exists

````php
    /**
     * A basic feature test songs.
     */
    public function testSongsOk(): void
    {
        $response = $this->get('/songs');

        $response->assertStatus(200);
    }
````
4. Save and execute test

        ./vendor/bin/sail artisan test --filter SongsTest

5. Test will fail. Create a route for `/songs` by editing `routes/web.php`

````php
Route::get('/songs', function () {
    return "Songs";
});
````

6. Create a new view at `resources/views/songs.blade.php`. Add basic HTML structure. Save the file.
7. Update the route for `/songs`

````php
Route::get('/songs', function () {
    return view('songs');
});
````

8. Use `Song` class in routes

````php
use Practicals\Song;
````

9. Update route to create song objects and pass them as:

````php
Route::get('/songs', function () {
    $song = new Song();
    $song->setTitle('With You');
    return view('songs', [ 'song' => $song ]);
});
````

10. Access this variable on the view `resrouces/views/songs.blade.php` as

````php
<table>
<tr>
<th>Title</th>
<th>Artist</th>
</tr>
<tr>
<td>{{ $song->getTitle() }}</td>
<td>{{ $song->getArtist() }}</td>
</tr>
</table>
````

11. Update route to pass multiple songs to the view

````php
Route::get('/songs', function () {
  $song1 = new Song();
  $song1->setTitle("Stan");
  $song1->setArtist("Eminem");

  $song2 = new Song();
  $song2->setTitle("Nothing Else Matters");
  $song2->setArtist("Metallica");

  $song3 = new Song();
  $song3->setTitle("With You");
  $song3->setArtist("A P Dhillon");

  return view('songs', [ 'songs' => [ $song1, $song2, $song3 ] ]); 
});
````

12. Update Blade view to loop over `songs` array

````php
<table>
<tr>
<th>Title</th>
<th>Artist</th>
</tr>
@foreach ($songs as $song)
<tr>
<td>{{ $song->getTitle() }}</td>
<td>{{ $song->getArtist() }}</td>
</tr>
@endforeach
</table>
````

13. Check the page at `/songs`
14. If everything is working, commit your changes and push your code

        git add .
        git commit -a -m 'Render songs from Song objects'
        git push origin main

### Reference links
1. [Displaying dynamic data with Blade](https://laravel.com/docs/10.x/blade#displaying-data)
2. [Using Loops to display an array of objects](https://laravel.com/docs/10.x/blade#loops)