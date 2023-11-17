### Assignment / Deliverable
1. Add `Song` class to PHP's autoload path as per PSR-4 guidelines
2. Push it to your repository (Total 1 commit)

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark: 
2. [OOP in PHP](https://github.com/mavenik/example-app/wiki/OOP-with-PHP) :white_check_mark: 
3. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Powershell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

4. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Steps
1. Open `composer.json` file for edits
2. Locate `autoload` section and add a line to `psr-4` section within it
````json
   "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Database\\Factories\\": "database/factories/",
            "Database\\Seeders\\": "database/seeders/"
        }
    },
````

3. Add a new line to include `practicals` directory
````json
   "autoload": {
        "psr-4": {
            "App\\": "app/",
            "Practicals\\": "practicals/",
            "Database\\Factories\\": "database/factories/",
            "Database\\Seeders\\": "database/seeders/"
        }
    },
````

4. Save `composer.json`
5. Update autoload paths by executing the following command inside `example-app` directory

        ./vendor/bin/sail composer dump-autoload -o

6. Open `practicals/Song.php` for editing
7. Update namespace as

        namespace Practicals;

8. Save `Song.php`
9. Commit and push your changes

        git add .
        git commit -a -m 'Add Practicals namespace as per PSR4 guidelines'
        git push origin main

### Reference Links
1. [PSR Standards](https://www.php-fig.org/psr/)
2. [PSR4](https://www.php-fig.org/psr/psr-4/)
