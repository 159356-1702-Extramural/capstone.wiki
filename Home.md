### Index
* [Team Meetings](#meetings)
* [Testing](#testing) 
* [Logging](#logging)
* [Workflow](#workflow)
* [File Structure](#file_structure)
* [Interesting Links](#interesting-links)

# <a name="meetings">Meetings</a>

On Monday, Wednesday, Saturday at 9pm

# <a name="testing"></a>Testing

To run unit tests and coverage tests locally run: `npm test`

You can have this run automatically every time you save a file by running: `npm run test:watch`

Test framework is [AVA](https://github.com/avajs/ava)

Coverage Tool is [Istanbul](https://istanbul.js.org/) - using the [NYC](https://github.com/istanbuljs/nyc) wrapper so it plays nice with AVA.

Hosting is [Heroku](https://www.heroku.com/)

URL of project is: [https://capstone-settlers.herokuapp.com/](https://capstone-settlers.herokuapp.com/)

**In-game testing**

* Disable robber: Test with `{url:3000}/?robber=disabled`
* Skip setup phase: `{url:3000}/?setup=skip`
* Extra cards: `{url:3000}/?startWithCards=20`
* Chain conditions with `&` eg, `{url:3000}/?startWithCards=20&setup=skip`

click through turns and you will see the rice roll [4,4] come up and a note in the backend console saying:
"robber disabled, changing roll to 8"

# <a name="logging">Logging</a>

Logging is using [Winston](https://github.com/winstonjs/winston)

Server logs can be accessed through Heroku using the 'More' dropdown.

# <a name="workflow">Workflow</a>

**Developer:**

When working on anything you should never work in master, first checkout master with `git checkout master` and then create a new branch using `git checkout -b <branch-name>`. Call `<branch-name>` something sensible: eg. `feature/login_screens` or `bugfix/fix_typo_on_tutorial`

When you have finished the work, commit your changes following the commit guide, and then checkout master with `git checkout master` - verify master is up to date with `git pull`, then checkout your work branch again.

To ensure that your changes will apply to the master on github without issue, in your branch run `git rebase master`. This will rewind your changes back to the point where your branch diverged from master and then replay over the top. If everything goes well you can then to a commit squash and push to github for a PR.

**Note:** if you previously pushed your branch to master, after a rebase you may need to force an overwrite with `git push origin <branch-name> -f`

** Squashing your commits**

If you have a great number of commits it can be preferable to squash those commits to make viewing the commit log cleaner and easier to identify large PR's. You can do this locally, and if you are merging a PR on github you can also select "Squash and merge" which is preferable (please clean up the commit messages when you do).

To squash commits locally:
    1. Run `git rebase -i <after-this-commit>`, where `<after-this-commit>` is the *earliest* commit you want to go back to, typically this will be your first commit on your branch (use `git log --oneline` to easily see commits and hashes).
    2. This will then lead to an editor window showing a list of commits; the first line should start with "pick", replace "**pick**" with "**squash**" on each line.
    3. When the editor is saved and closed `git` will do its stuff, if there are any issues it will inform you.
    4. Once complete, you will need to force update your branch with `git push <branch> -f` as this changes the commit history.

**Reviewer:**

1. Pull the dev branch to your local copy
2. Review the code and test it works as expected
3. Accept the pull request to merge into master using the "Squash and Merge" option
4. Delete the merged branch by click on the delete branch button in the PR
5. Updating master will trigger an automatic deployment
6. Tag the merge commit with a release number

* [Travis-CI](https://travis-ci.org/159356-1702-Extramural/capstone)
* [Coveralls](https://coveralls.io/github/159356-1702-Extramural/capstone)

If Heroku doesn't auto deploy you can log into Heroku and manually deploy.

### Commit Messages
In general, please follow the points below;

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how

The reasoning here is that it allows us to get an instant overview of a commit via one-line, and if we need more detail then the body gives us that. Good commit messages are essential.

See more here; [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/)

# <a name="file_structure">File Structure</a>

Basic file structure (feel free to improve this if you have any ideas)

```
root
|-- app            // Server Side Code
|   |-- game       // Game logic
|   +-- views      // HTML templates
|
|-- tests          // Test Files
|
+-- public         // Front end assets and scripts
    |-- css
    |-- images
    |-- fonts
    +-- js
```
# <a name="interesting-links"></a>Interesting links

## Node
* [Nodeschool](https://nodeschool.io/)
* [Debugging Node](https://nodejs.org/en/docs/guides/debugging-getting-started/)

## Game development
* [Creating a multiplayer game with Node.js](http://rubentd.com/blog/creating-a-multiplayer-game-with-node-js/)

## Git
* [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)
* [Mastering Issues](https://guides.github.com/features/issues/)
* [Git Workflow](https://guides.github.com/introduction/flow/)

## Other
* [JS Style Guide](https://github.com/airbnb/javascript/tree/es5-deprecated/es5)
* [JSDoc](http://usejsdoc.org/index.html)
* [Semantic Versioning](http://semver.org/)
* [Github labeling](https://medium.com/@dave_lunny/sane-github-labels-c5d2e6004b63)
* [lighter Github Labeling](https://medium.com/@dave_lunny/sane-github-labels-c5d2e6004b63)