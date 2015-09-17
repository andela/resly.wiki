#Circle CI integration

The main repository is already set up on CircleCI so you don't need to do this. However these notes are here for your reference should you wish to set up CircleCI in a future Laravel project.

##circle.yml

first step is to create a file called `circle.yml` and place this in the root of your repository. What this file will do is override some of the default settings that are assumed by CircleCI.

The main setting we need to override is the PHP version. As of the time of writing CircleCI assumed that your php project requires PHP version `5.3`. Laravel 5.1 however requires PHP version `5.5`. So in that circle.yml let's write the following:

```
machine:
  php:
    version: 5.5.11
```

*save the file*, commit and push.

##CircleCI

If you login to your CircleCI account and navigate to add projects you should be able to find a list of repositories you contribute to. Select you repository and click on the build button.

This first build will probably fail due to the fact that Laravel was unable to find an `APP_KEY`environment variable. On the project settings page you should see an entry called `environment variables`. Create `APP_KEY` and set it's value to anything that's 32 characters long. e.g `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`.

Now you can go back to the failed build and click `rebuild`.

Done!