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

# <a name="logging">Logging</a>

Logging is using [Winston](https://github.com/winstonjs/winston)

Server logs can be accessed through Heroku using the 'More' dropdown.

# <a name="workflow">Workflow</a>

Submitter:
1. When making an update create a branch from master. Call it something sensible: eg. `feature/login_screens` or `bugfix/fix_typo_on_tutorial`
2. Do your development on the new branch you've created
3. Commit your changes and push the branch up to Github
4. Log into Github and create a pull request
5. Check Travis-CI for any error

Reviewer:
1. Pull the dev branch to your local copy
2. Review the code and test it works as expected
3. Accept the pull request to merge into master
4. Updating master will trigger an automatic deployment
5. Tag the merge commit with a release number

* [Travis-CI](https://travis-ci.org/159356-1702-Extramural/capstone)
* [Coveralls](https://coveralls.io/github/159356-1702-Extramural/capstone)

If Heroku doesn't auto deploy you can log into Heroku and manually deploy. 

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
* [Semantic Versioning](http://semver.org/)