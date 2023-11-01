### Assignment / Deliverable
1. Define two classes in PHP and push individual commits for each class (total 2 commits)

#### Class definitions
1. Define a readable and maintainable PHP class named `Song` with getter and setter functions for the following properties. Use appropriate code comments and variable names. Save it as `practicals/Song.php`.

| Property Name |
| ------------- |
| title |
| artist |
| genre |
| tempo |

2. Define a readable and maintainable PHP class named `Practical` with following static functions. Use appropriate code comments and variable names. Save it as `practicals/Practical.php`.

| Function name | Functionality |
| ------------- | ------------- |
| printHello | Prints "Hello, World!" |
| add | Takes two numbers as arguments. Returns the sum of two numbers. |
| generateFibonacciSequence | Takes an integer 'n' as argument. Returns an array of Fibonacci sequence containing 'n' integers.' |

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark: 
2. [Basic Practicals in PHP](https://github.com/mavenik/example-app/wiki/Basic-practicals-in-PHP) :white_check_mark: 
3. [Readability and Maintainability](https://github.com/mavenik/example-app/wiki/Readability-and-Maintainability) :white_check_mark: 
4. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Poweshell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

5. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Common Steps
1. Write or generate readable and maintainable code with code comments and appropriate variable names
2. Save file
3. Execute code with `./vendor/bin/sail php <file-path>`

    E.g. `./vendor/bin/sail php practicals/Song.php`
4. Note successful execution - Zero errors. Depending upon your code, you may or may not receive any output because we are only defining classes, not executing them yet. So even a blank output is okay. Make sure that there are no errors reported.
5. Commit changes with

        git add .
        git commit -a -m 'Add <class name> class'
6. Push to repository

    `git push origin main`