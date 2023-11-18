### Assignment / Deliverable
1. Create a database model for `Song`
2. Hook this newly created model to `/songs` route
3. Push it to your repository (Total 1 commit)

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark: 
2. [OOP in PHP](https://github.com/mavenik/example-app/wiki/OOP-with-PHP) :white_check_mark: 
3. [PSR4](https://github.com/mavenik/example-app/wiki/Class-Assignment-%E2%80%90-PSR4) :white_check_mark: 
4. [Class Assignment - Songs](https://github.com/mavenik/example-app/wiki/Class-Assignment-%E2%80%90-Songs-page) :white_check_mark: 
5. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Powershell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

6. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Steps
1. Create a new model for `Song`

````
./vendor/bin/sail artisan make:model Song --all
````

2. Inspect files created by this command using

````
git status
````

3. Open the newly created model to add database fields to it. Open the file `app/Models/Song.php` for edits. Add the following line inside this class to define two fields.

````php
protected $fillable=['title', 'artist'];
````

4. Update database migration to create database columns. Find a file named `database/migrations/<timestamp>_create_songs_table.php` and open it for edits.

````php
$table->string('title');
$table->string('artist');
````

5. Check if the model shows any existing attributes

````
./vendor/bin/sail artisan model:show Song
````

6. Execute database migrations to create database table

````
./vendor/bin/sail artisan migrate
````

7. Drop the table and re-run migration

````
./vendor/bin/sail artisan migrate:fresh
````

8. Add some seed data to `Song` database. Open `database/seeders/SongSeeder.php` for edits.

````php
    use App\Models\Song;

    /**
     * Run the database seeds.
     */
    public function run(): void
    {

        // Seed a few songs
        Song::create([
            'artist' => 'Eminem',
            'title' => 'Stan',
        ]);

        Song::create([
            'artist' => 'A P Dhillon',
            'title' => 'With You',
        ]);

    }
````

9. Seed the database with seed data

````
./vendor/bin/sail artisan db:seed --class=SongSeeder
````

10. Inspect the model again. It should show these newly created attributes.

````
./vendor/bin/sail artisan model:show
````

11. Commit your work with

````
git add .
git commit -a -m 'Create Song database model'
git push origin main
````

### Reference links
1. [Eloquent - Getting Started](https://laravel.com/docs/10.x/eloquent)