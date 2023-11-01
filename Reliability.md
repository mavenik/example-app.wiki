### Assignment / Deliverable
1. Write a PHP unit test to test `add()` function of `Practical` class created in the previous assignment
2. Push it to your repository (Total 1 commit)

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark: 
2. [Basic Practicals in PHP](https://github.com/mavenik/example-app/wiki/Basic-practicals-in-PHP) :white_check_mark: 
3. [Readability and Maintainability](https://github.com/mavenik/example-app/wiki/Readability-and-Maintainability) :white_check_mark:
4. [OOP in PHP](https://github.com/mavenik/example-app/wiki/OOP-with-PHP) :white_check_mark: 
5. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Powershell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

6. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Steps
1. Generate a new unit test using
    
    `./vendor/bin/sail artisan make:test PracticalTest --unit`
2. Copy the following code and paste it in `tests/Unit/PracticalTest.php`

````php
<?php

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;

require(__DIR__.'/../../practicals/Practical.php');
use practicals\Practical;

class PracticalTest extends TestCase
{
    /**
     * A basic unit test example.
     */
    public function testAdd(): void
    {
        $this->assertEquals(Practical::add(1,3), 4);
    }
}

?>
````
3. Execute tests with

    `./vendor/bin/sail artisan test`
4. Tests should pass without errors
5. Commit your unit test case

        git add .
        git commit -a -m 'Add unit test case for Practical class'
6. Push to repository

    `git push origin main`