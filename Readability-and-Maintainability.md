### Assignment / Deliverable
1. Update code for all practicals with code comments and appropriate variable names
2. Push individual commits for each of the following programs (total 5 commits)
   
| S. No. | Program |
| ------ | ------- |
| 1 | Hello World |
| 2 | Number swapping |
| 3 | Fibonacci sequence |
| 4 | Factorial of a number |
| 5 | Inverted triangle pattern |

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark: 
2. [Basic Practicals in PHP](https://github.com/mavenik/example-app/wiki/Basic-practicals-in-PHP) :white_check_mark: 
3. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Poweshell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

4. Open another terminal / Ubuntu app (for WSL users)

    `cd example-app`

### Common steps
1. Write or generate readable and maintainable code with code comments and appropriate variable names
2. Save code file
3. Execute code
4. Verify successful execution
5. Commit changes
6. Push to repository

### Hello World example
1. Update or generate readable and maintainable code via ChatGPT to print "Hello, World!" in PHP. Add appropriate code comments to explain what each line does. Update variables to have self-descriptive names.

![](https://github.com/mavenik/example-app/assets/717284/f1aefe62-d580-4e07-a937-f1ad8c5088b2)

2. Update and save into existing code file itself E.g. `practicals/helloworld.php`. DO NOT create a new file.
3. Execute PHP script

    `./vendor/bin/sail php practicals/helloworld.php`
4. Note and verify successful execution and output
5. Commit changes

    `git commit -a -m 'Update hello world program for readability and maintainability'`
6. Push to repository

    `git push origin main`