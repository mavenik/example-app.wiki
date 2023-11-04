### Objective
To ensure code reliability by writing tests

### Assignment / Deliverable
1. Write a Unit test that asserts `add` function of `Practical` class only accepts numeric values and strings
2. Write a Unit test that asserts `generateFibonacciSequence` function of `Practical` class only accepts integer values
3. Write a Unit test that asserts `setTempo` function of `Song` class only accepts integer or integer string values (float or non-numeric values are not allowed)

### Common Steps
1. Edit existing `PracticalTest` unit test with new test cases
2. Add a new unit test for `Song` class

    `./vendor/bin/sail artisan make:test SongTest --unit
3. Add test cases for `SongTest`
4. Add new unit test to version control

    `git add .`
5. Commit changes

    `git commit -a -m 'Add test cases for Practical and Song classes`
6. Push to repository

    `git push origin main`

### List of test cases
| Class -> Function | Test case | Assertion |
| ----------------- | --------- | ---------------- |
| Practical::add | testAddAcceptsFloat | `1.5` + `3.5` equals `5.0` |
| Practical::add | testAddAcceptsFloatInteger | `1.5` + `2` equals `3.5` |
| Practical::add | testAddAcceptsIntegerString | `"1"` + `"2"` equals `3` |
| Practical::add | testAddAcceptsFloatString | `"1.4"` + `"3.14"` equals `5.54` |
| Practical::add | testAddRejectsAlphabetString | Expect `InvalidArgumentException` when `"abc"` + `"xyz"` |
| Practical::add | testAddRejectsAlphanumericString | Expect `InvalidArgumentException` when `"a1"` + `1` |
| Practical::generateFibonacciSequence | testFibonacciAcceptsInteger | Argument `4` returns `[0, 1, 1, 2]` |
| Practical::generateFibonacciSequence | testFibonacciRejectsIntegerString | Expect `InvalidArgumentException` when argument is `"4"` |
| Practical::generateFibonacciSequence | testFibonacciRejectsAlphabetString | Expect `InvalidArgumentException` when argument is `"abc"` |
| Practical::generateFibonacciSequence | testFibonacciRejectsFloat | Expect `InvalidArgumentException` when argument is `3.5` |
| Song::setTempo | testSetTempo | Perform `setTempo(60)`. Assert `getTempo()` equals `60`. |
| Song::setTempo | testSetTempoAcceptsIntegerString | Perform `setTempo("60")`. Assert `getTempo()` equals `60`. |
| Song::setTempo | testSetTempoRejectsAlphabetString | Expect `InvalidArgumentException` when `setTempo("60 BPM")` |
| Song::setTempo | testSetTempoRejectsFloat | Expect `InvalidArgumentException` when `setTempo(60.5)` |

### Reference link
[PHPUnit Assertions](https://docs.phpunit.de/en/9.6/assertions.html)