## Before We Begin
* We are going to set up the [batten-stub](https://github.com/mikecaines/batten-stub) project. It's a bare bones example that uses batten. It provides both *website* and *terminal* examples.
* Make sure your system meets the [[requirements|Requirements]].
* You should be familiar with Linux, Apache, and PHP.
* Throughout the guide, if you see a reference to `$project` in a file path, it means the path is relative to your batten-stub project directory. For example, if your batten-stub project directory is located at `/var/www-multi/batten-stub`, and the guide mentions the `$project/files` directory, we are talking about the directory located at `/var/www-multi/batten-stub/files`.
* As long as everything is set up correctly, all PHP errors or debug messages should be saved to a file at `$project/files/logs/php.log`.
* We are going to enable *debug* mode. You only want to do that in a test environment. Never enable debug mode in production.

## Getting Started
1. Checkout a copy of the [batten-stub](https://github.com/mikecaines/batten-stub) project. **Note!** We want to check out a copy of *batten-stub*, not *batten-php*! A copy of batten-php is included in batten-stub. I like to checkout the project to `/var/www-multi/batten-stub`.
1. Make sure to recursively init and update all git submodules. You can do this by going to the `$project` directory and running `git submodule update --init --recursive`.
1. Make sure Apache has *read* access to the `$project` directory. Also make sure Apache has *write* access to the `$project/files` directory (and all of its sub-directories).
1. Copy `$project/infrastructure/apache/site.example.conf` to `site-dev.conf` and modify it as needed. This your apache config file. Symlink this file to `/etc/apache2/sites-available/batten-stub.conf`. Start the site by running `sudo a2ensite batten-stub`. Note that the actual website document root is located at `$project/www`, not `$project`.
1. Copy `$project/www/__/app/config.example.php` to `config.php`. Open up the file and enable debug mode. Do the same thing for the `$project/scripts/app/config.example.php` file.

You should be able to access the website now by visiting `http://localhost`. If not, check the [[Troubleshooting]] guide, or [report an issue](https://github.com/mikecaines/batten-php/issues).

You should also be able to access the terminal by going to the `$project` directory and running `php -f ./scripts/execute.php -- --module=simpleTest --verbose=1`.

## Copying `batten-stub`
To-do: instructions for *copying* batten-stub so that you can create your own base.

## Further Reading
* [[Tutorial]]
* [[Troubleshooting]]
* [[Examples]]
* [[About]]