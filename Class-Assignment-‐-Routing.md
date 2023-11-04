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

### Reading reference
1. https://laravel.com/docs/10.x/routing

2. https://laravel.com/docs/10.x/http-tests

3. https://laravel.com/docs/10.x/blade