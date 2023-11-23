### Assignment / Deliverable
1. Create a static HTML page to list songs. Static page should be accessible at `/songs_static`. Take any Spotify playlist page for reference.
![](https://github.com/mavenik/example-app/assets/717284/e6c75597-9e0a-4c9f-a39c-88dd257454b5)

2. Use HTML and CSS best practices to create a tableless layout with the following elements. Use CSS grid if required.
    1. Sidebar to display a list of saved playlists
    2. Header to display some basic information of a playlist being played with "Edit Playlist" and "New Playlist" link buttons on the right
    3. Main content area to display a list of songs in a tableless table with following headers and each row as song content
        1. Serial No
        2. Song title
        3. Artist Name
        4. Album Name
        5. Duration
    4. Footer to display copyright, about, etc links
3. Use the same layout with main content as a form that has
    1. Input field to set Playlist Name
    2. Dropdown to select from a list of songs. Defaults to none.
    3. Save button link
3. Push it to your repository (Total 1 commit)

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark:  
2. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Powershell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

3. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Steps
1. Write a failing test case in `SongsTest.php` to assert 200 OK status for `/songs_static`
2. Create a new view at `resources/views/songs_static.blade.php`. Add your HTML code in this file.
3. Update your `/songs_static` route to something simple as

````php
Route::get('/songs_static', function () {
    return view('songs_static');
});
````
4. Make sure that all tests pass
5. Commit and push your work as usual

````
git add .
git commit -a -m 'Add a static HTML page to display songs'
git push origin main
````