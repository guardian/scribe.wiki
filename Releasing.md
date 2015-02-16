# Releasing

Scribe is released via both [Bower](http://bower.io/) and [NPM](https://www.npmjs.org). You will need an NPM account and someone in the team will need to add you to the Scribe maintainers list.

## Bower
* `git checkout master`
* Run `./release.sh [ <newversion> | major | minor | patch | build ]` (we use
  [mversion](https://github.com/mikaelbr/mversion#usage-cli)). (If releasing a
  plugin, run the script inside this repository from the plugin’s directory.)
* Checkout the `dist` branch to check you're happy with the compilation result.
  If you are, run `git push && git push --tags`. (The `dist` tree is for
  distribution via Bower).

## npm
* `git checkout master`.
* Update `CHANGELOG.md`
* Update the version number in `package.json`
* Commit with message of `v<number>`
* `git push`
* Run `npm publish`

### Update example
* `git checkout gh-pages`
* `git pull`
* Update necessary dependency versions in `bower.json`. Check `bower ls` to see
  which components need updating.
* `bower install`
* `bower prune`
* `git add --update .` (don't include untracked files from source Bower
  components)
* Commit using version number as the message (OR plugin version)
* `git push`

Finally check the [example page](http://guardian.github.io/scribe)