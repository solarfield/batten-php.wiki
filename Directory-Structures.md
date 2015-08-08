## The `batten-stub` Project Directory
The batten-stub project is structured like this:

	batten-stub/
		external/        (dependencies, external toolkits)
		files/           (private files such as logs)
		infrastructure/  (config files for apache, etc.)
		scripts/         (contains a terminal app)
		www/             (contains a web app)

### The `scripts` Directory
This directory contains a terminal app. It might contain modules to do things such as rebuild a search index every night. Modules can be called from CRON.

	scripts/
		App/          (app package directory)
		bootstrap.php (app bootstrap file)
		execute.php   (app boot file)
		config.php    (app configuration file)
		
* The `execute.php` file: This is the entry point for all terminal app requests. See [[Terminal Apps]] for more info.

### The `www` Directory
This directory contains a web app/site. Its modules can be thought of as templates for the various pages/screens throughout the site. They might do things like provide a search page, show a list of articles, and display a single article.

	www/
		__/             (the 'underscore' directory, see below)
			App/          (app package directory)
			bootstrap.php (app bootstrap file)
			config.php    (app configuration file)
		index.php       (app boot file)
		
* The `__` directory: For web apps, it's sometimes nice to stuff all the system internals into a semi-hidden directory, so that there is no overlap with the public URL's. That's what this is. It's optional.
* The `www` directory: This is also the directory that is set as the document root for the web server.
* The `index.php` file: This is the entry point for all web app requests. See [[Web Apps]] for more info.

## The `App` Directory
To-do

### The `Modules/*` Directories
To-do

## The `Plugins/*` Directories
To-do
