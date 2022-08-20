# Common rules for contributing to acme.sh



### 1. The file shebang must be `sh` not `bash`

    acme.sh is a `unix shell` script,  not just a `bash` script.

    If you want to contribute your script, the shebang must be: 
    ```sh
    #!/usr/bin/env sh
    ```
    After the installation, acme.sh could change the shebang to bash to get better performance if you have bash on your machine.

    Of course, if you just use it on your own, it can be any valid shebang on your machine. It could be `sh` or `bash`, it's up to you.



### 2. Please create a new issue for future bugs
Please report a new issue here: `" Report bugs to xxxx dns api"`  https://github.com/Neilpang/acme.sh/issues

And please watch to that issue. Any future bug will be reported there.

Example: https://github.com/Neilpang/acme.sh/issues/2057




