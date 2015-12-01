1. Please install this [Google App Engine SDK For Python](https://cloud.google.com/appengine/downloads#Google_App_Engine_SDK_for_Python).

2. Run SDK app to create symlinks for `dev_appserver.py`.

3. Run `npm install` in __voice-memos/__.

  3.1. If you're using node >= 4.0, you should propably run `npm uninstall --save-dev gulp-sass` and then `npm install --save-dev gulp-sass`.

4. Run `gulp` in __voice-memos/__.

5. Run `dev_appserver.py voice-memos/`

6. Enjoy your local version of app :).