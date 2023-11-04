### Objective
To learn routing in PHP Laravel framework

### Assignment
Write tests to assert following routes exist

1. `/veggies/baigan` which prints `Baigan` on the browser
2. `/veggies/{veggieName}` which accepts `veggieName` and prints the `veggieName` value on the browser
3. `/veggies/{veggieName}` which only accepts Baigan, Bhindi, Aaloo, Gobhi but returns 404 for anything else E.g. Pyaaz, Adrak, Lassan
4. `/veggies` view which shows a list of available vegetables in a table
5. `/songs` view which reads from a list of `Song` class objects and shows the list over an HTML page

Create routes and ensure that tests pass

### Reading reference
https://laravel.com/docs/10.x/routing