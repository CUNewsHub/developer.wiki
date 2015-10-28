### The front-end directory has the following structure:
    .
	├── media
	│   └── profile_pictures
	│       └── 2015
	├── static
	│   ├── external
	│   │   └── js
	│   └── newshub
	│       ├── css
	│       └── js
	├── static-only
	│   ├── admin
	│   │   ├── css
	│   │   ├── img
	│   │   └── js
	│   ├── django_tinymce
	│   ├── external
	│   │   └── js
	│   ├── newshub
	│   │   ├── css
	│   │   └── js
	│   └── tiny_mce
	│       ├── langs
	│       ├── plugins
	│       ├── themes
	│       └── utils
	└── templates
	    └── newshub
	        ├── article
	        └── framework

The only files that should be updated under development are found in `static` and `templates`. The first stores all the js, css, and img files which the developers are using. The second contains all the .html files.

The `media` directory stores all the files uploaded by the user, the `static-only` is serving the static files under development. As you can see, the folders under `static` are included in `static-only`. It is because Django is configured to collect all the static files to `static-only` and so it finds the `static` folder, which is associated with our application, newshub. The other folders under `static-only` are included by third party apps that we are using.

**To collect static files** go into `back-end` directory, and run `./manage.py collectstatic`. **Note**: you might need to do it every time you modify a .css, .js file under `static/newshub`.

### structure of the `static` folder

`external`: this folder should be used to store third party .css and .js files which are included by you, such as jQuery, Bootstrap etc.

`newshub`: this folder should contain all the .css, .js files which are written by you from scratch. 