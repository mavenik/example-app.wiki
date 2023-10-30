### Assignment / Deliverable
One commit each for the following programs (total 5 commits)
1. Hello World program in PHP
2. Number swapping program in PHP
3. Generate Fibonacci sequence in PHP
4. Generate factorial of a number in PHP
5. Generate an inverted triangle pattern on PHP command line
````
* * * * * 
* * * * 
* * * 
* * 
* 
````

### Prerequisites
1. [Environment Setup](https://github.com/mavenik/example-app/wiki/Environment-Setup) :white_check_mark: 
2. Laravel app running in Ubuntu/macOS terminal (NOT on Windows Command Prompt or Poweshell) :white_check_mark: 

        cd example-app
        ./vendor/bin/sail up

3. Open another terminal / Ubuntu app (for WSL users)
4. Create a directory to place your basic practicals

        cd example-app
        mkdir practicals

### Common steps
1. Write or generate code
2. Save code to file
3. Execute program

    `./vendor/bin/sail php <file-path>`
4. Note successful output
5. Add file to version control (git)
6. Commit changes
7. Push commit to repository

### Hello World example
1. Write or generate code via [ChatGPT](https://chat.openai.com)

````php
<?php
    echo "Hello, World!";
?>
````

2. Save code to file E.g. `practicals/helloworld.php`
3. Execute the program

    `./vendor/bin/sail php practicals/helloworld.php`

4. Program should print "Hello, World!" on terminal
5. Add file to version control

    `git add practicals/helloworld.php`
6. Commit changes

    `git commit -a -m 'Add hello world code``
7. Push changes
    `git push origin main`