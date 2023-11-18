### Assignment / Deliverable
1. Update route for `/songs` to now display songs from the database instead of a static set of data
3. Push it to your repository (Total 1 commit)

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark: 
2. [OOP in PHP](https://github.com/mavenik/example-app/wiki/OOP-with-PHP) :white_check_mark: 
3. [PSR4](https://github.com/mavenik/example-app/wiki/Class-Assignment-%E2%80%90-PSR4) :white_check_mark: 
4. [Class Assignment - Songs](https://github.com/mavenik/example-app/wiki/Class-Assignment-%E2%80%90-Songs-page) :white_check_mark: 
5. [Class Assignment - Database modeling](https://github.com/mavenik/example-app/wiki/Class-Assignment-%E2%80%90-Database-modeling) :white_check_mark: 
6. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Powershell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

7. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Steps
1. Open `routes/web.php` for edits
2. Use our newly created model class for `Song` by replacing our old `Practicals\Song` with the following

````php
use App\Models\Song;
````

3. Rename the old route to something like `/songs_static` so that we can create a new one at `/songs`
4. Create a new route for `/songs`

````php
Route::get('/songs', function () {
    return view('songs', [ 'songs' => Song::all() ] );
});
````

5. Update the view to use attributes from the database E.g. by replacing `$song->getArtist()` with `$song->artist`
6. Check the view on the browser at `/songs`
7. If everything looks good, commit and push your work as usual :)

````
git commit -a -m 'Update songs view to read from database'
git push origin main
````