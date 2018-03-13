# Storing files - Strategy

## Database vs Filesystem

According to many people on stackoverflow, it's generally better to use the filesystem, as that's the intended purpose of it. Storing in a database is expensive in terms of space and latency for an image. For our project, we will store the image on the FS and store only the path to this image in the database.

## Security

Store the file in a path outside of the html root (i think if we add this path to the STATIC list in the settings.py file, django will handle the serving of these files well enough for us). Afterward, it may be useful to obfuscate the path from the url, making it impossible to access the files without the proper credentials.

## htaccess

.htaccess is a method of providing access mechanisms at a directory level, [[link](https://stackoverflow.com/questions/14083882/configure-htaccess-to-serve-static-django-files)]

Some help that may occur in the future is:
https://stackoverflow.com/questions/14083882/configure-htaccess-to-serve-static-django-files