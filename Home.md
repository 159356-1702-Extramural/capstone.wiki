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

Disable robber: Test with `{url:3000}/?robber=disabled`

click through turns and you will see the rice roll [4,4] come up and a note in the backend console saying:
"robber disabled, changing roll to 8"

# <a name="logging">Logging</a>

Logging is using [Winston](https://github.com/winstonjs/winston)

Server logs can be accessed through Heroku using the 'More' dropdown.

# <a name="workflow">Workflow</a>

Developer:
1. When making an update create a branch from master. Call it something sensible: eg. `feature/login_screens` or `bugfix/fix_typo_on_tutorial`
2. Do your development on the new branch you've created
3. Commit your changes and push the branch up to Github
    1. Merge the current master into your dev branch so the reviewer doesn't have to resolve any merge conflicts
4. If you have many commits in the PR, it may be preferable to squash those commits;
    1. Run `git rebase -i <after-this-commit>`, where after-this-commit is the *earliest* commit you want to go back to, typically the one just before your own work.
    2. This will then lead to an editor window showing a list of commits; the first line should start with "pick", leave this as is and replace "**pick**" with "**squash**" on the lines after this line.
    3. When the editor is saved and closed `git` will do its stuff, if there are any issues it will inform you.
    4. Once complete, you will need to force update your branch with `git push <branch> -f`
5. Log into Github and create a pull request
6. Check Travis-CI for any error

Reviewer:
1. Pull the dev branch to your local copy
2. Review the code and test it works as expected
3. Accept the pull request to merge into master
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