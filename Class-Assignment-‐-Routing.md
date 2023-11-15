### Objective
To learn routing in PHP Laravel framework

### Assignment
Write tests to assert following routes exist

1. `/veggies/baigan` which prints `Baigan` on the browser
2. `/veggies/{veggieName}` which accepts `veggieName` and prints the `veggieName` value on the browser
3. `/veggies/{veggieName}` which only accepts `baigan, bhindi, aaloo, gobhi` but returns 404 for anything else E.g. `pyaaz, adrak, lassan`
4. `/veggies` view which shows a list of available vegetables in a table
5. `/songs` view which reads from a list of `Song` class objects and shows the list over an HTML page

Create routes and ensure that tests pass

### Common Steps
1. Generate an example feature test `BaiganTest`

     `./vendor/bin/sail artisan make:test BaiganTest`
2. Open the test case in a code editor

    `vim tests/Feature/BaiganTest.php`
3. Update example function with URL `/veggies/baigan`. Save file.
4. Execute test as
    `./vendor/bin/sail artisan test --filter BaiganTest`
5. Open `routes/web.php`
6. Add a new route
7. Update test case file

````php
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Foundation\Testing\WithFaker;
use Tests\TestCase;

class BaiganTest extends TestCase
{
    /**
     * A basic feature test baigan.
     */
    public function testBaiganOK(): void
    {
        $response = $this->get('/veggies/baigan');

        $response->assertStatus(200);
    }

    /**
     * Feature to test all veggies
     */
    public function testVeggiesOK(): void
    {
      $response = $this->get('/veggies/bhindi');

      $response->assertStatus(200);
    }

    /**
     * Feature to test seeing aaloo gobhi
     */
    public function testVeggiesSeeAalooGobhi(): void
    {
      $response = $this->get('/veggies/aaloo');

      $response->assertSee("aaloo");

      $response = $this->get('/veggies/gobhi');

      $response->assertSee("gobhi");
    }

    /**
     * Feature to test seeing baigan, bhindi, aaloo, gobhi but reject
     * pyaas, adrak, lassan
     */
    public function testVeggiesAdrakLassan(): void
    {
      $response = $this->get('/veggies/baigan');
      $response->assertSee("baigan");

      $response = $this->get('/veggies/bhindi');
      $response->assertSee("bhindi");

      $response = $this->get('/veggies/aaloo');
      $response->assertSee("aaloo");

      $response = $this->get('/veggies/gobhi');
      $response->assertSee("gobhi");

      // Reject pyaaz adrak lassan xkjbcjhbvxcj
      $response = $this->get('/veggies/pyaaz');
      $response->assertStatus(404);

      $response = $this->get('/veggies/adrak');
      $response->assertStatus(404);

      $response = $this->get('/veggies/lassan');
      $response->assertStatus(404);

      $response = $this->get('/veggies/jvhjvsdfsfvsj');
      $response->assertStatus(404);

    }


    /**
     * Feature to test seeing all veggies
     */
    public function testVeggiesSeeAll(): void
    {
      $response = $this->get('/veggies');

      $response->assertStatus(200);

      $response->assertSee('Baigan');
      $response->assertSee('Bhindi');
      $response->assertSee('Aaloo');
      $response->assertSee('Gobhi');
    }
}
?>
````
8. Execute tests with `./vendor/bin/sail artisan test --filter BaiganTest`. Pass tests by making relevant changes to `routes/web.php`
9. Create a new view at `resources/views/veggies.blade.php`
10. Add relevant HTML code. Make all tests pass.
11. Commit changes with

````
git add .
git commit -a -m 'Add routes for veggies'
````

12. Push changes with `git push origin main`

### Reading reference
1. https://laravel.com/docs/10.x/routing

2. https://laravel.com/docs/10.x/http-tests

3. https://laravel.com/docs/10.x/blade