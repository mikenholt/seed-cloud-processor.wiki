Pull requests into `master` branch must be squashed on commit.  

## Commits
Commit messages for development branches can be structured however you like.

**ALL** commits to master branch should follow the [AngularJS Git Commit Message Conventions](https://docs.google.com/document/d/1QrDFcIiPjSLDn3EL15IJygNPiHORgU1_OOAqWjiDU5Y/edit?pref=2&pli=1#heading=h.uyo6cb12dt6w).

### TLDR: 
Commit messages in `master` should be structured like this:
  
```
{type}({scope}): {message}
```
#### `type`
 - **feat**: A new feature
 - **fix**: A bug fix
 - **docs**: Documentation only changes
 - **style**: White-space, formatting, missing semi-colons, etc
 - **refactor**: A code change that neither fixes a bug nor adds a feature
 - **perf**: A code change that improves performance
 - **test**: Adding missing tests
 - **chore**: Changes to the build process or auxiliary tools/libraries/documentation

#### `scope`
The section of the codebase that the commit touched.  Use '*' if a commit touches many parts or is harder to define a specific section. 

#### `message`
Short description of the change. 
- use imperative, present tense: “change” not “changed” nor “changes”
- don't capitalize first letter
- no dot (.) at the end


#### Examples
 - `feat(commands): added run command`
 - `fix(utils): fixed docker url concat function`
 - `docs(*): updated license`
 - `chore(*): added TravisCI build config`
 - [Check out the commit history of `master`](https://github.com/mikenholt/seed-cloud-processor/commits/master)



## Releasing
**Releasing is currently on hold baring [this PR getting merged.](https://github.com/semantic-rs/semantic-rs/pull/138)**

This project is configured to use `semantic-rs` as an automated versioning and release mechanism.

The next version number is decided depending on type of commits since the last release. A **feat** will trigger a minor version bump, a **fix** a patch version bump. The other types don't cause a release.

However, should you make a breaking change, you need to document this in the commit message as well. Include **BREAKING CHANGE** in the body of the commit message and add information what changed and how to change existing code to make it work again (if possible). This will then trigger a major version bump.

### Usage: 
 1. `$ git checkout master` in your dev environment.
 2. `$ git pull` to ensure you in line with `origin master` 
 3. `$ semantic-rs` to get a dry-run of what will be done. ([installing and setting up `semantic-rs`](https://github.com/semantic-rs/semantic-rs#usage))
 4. `$ semantic-rs -w=yes` to create a tagged release on Github and Cargo.

[More Info](https://fnordig.de/2016/03/29/releasing-rust-projects-the-automatic-way/)

