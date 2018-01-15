The Mime Industries Learn site is built on the Jekyll static site generator. There are a few steps to go through before making changes to the site:

### Check out the site locally

You can either use the command line git tool or the GitHub app to check out this repository.

### Create a new branch

Create a new branch for your new content to live in. This lets you test the build before making it live.

### Make your changes

All of the content in the learn documents lives in _docs and the images live in "assets/docs". The convention is to use a folder in here with the matching name of your file.

If you want to add a new document, copy an existing one, change the metadata at the top (title, description, tags, etc) and then write your content. It is in [Markdown](https://guides.github.com/features/mastering-markdown/) format.

You can test your changes locally by:
 - installing ruby
 - running "bundle install" in the folder you checked out
 - running "bundle exec jekyll serve --watch" to build the site and serve it locally

### Commit your changes

Make a commit to your new branch and then you can either test it locally by running:

```bundle exec htmlproofer ./_site --alt-ignore "/.*/" --disable-external --allow-hash-href --url-ignore "/#.*=.*/"```

or ./bin/test if on unix based OS. This will check for dead links, badly inked images, etc.

Alternatively, you can make a pull request which will be tested automatically.

### Merge your changes

If the tests were successful then you can merge in these changes by merging the pull request. It's good to let others comment on the pull request before it gets merged.

