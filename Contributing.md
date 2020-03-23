# Contribution Guide

## How to Contribute

1. Clone the `glints-aries` repo
   - For Glints engineers: you do not have to fork the repo. This allows other engineers to easily access your branches.
2. Create a branch (see [Branch-Naming](#Branch-Naming))
3. Commit your changes and push the code
4. Submit a PR
   - request a review from the Glints Aries maintainer (currently [@franciscrispin](https://github.com/franciscrispin))
   - assign yourself to the PR
   - add appropriate label(s)
   - reference any relevant issues or PRs by pasting the links in the comments
   - resolve any merge conflicts before submitting the PR
5. Once the PR is approved, the reviewer will merge the PR and [publish](#How-to-Publish-a-New-Version) a new version of the library

### Branch Naming

- New features or enhancements: `feature/feature-name`
- Bugs or hotfixes: `hotfix/hotfix-name`
- Writing tests: `test/component-name`
- Documentation: `doc/documentation-name`

## Guidelines

### 1. All components should have good test coverage.

We are in the process of documenting how we define test coverage that is "good".

### 2. Update the ComponentStory if necessary.

Example:

[ButtonStory](https://github.com/glints-dev/glints-aries/blob/v4/stories/General/ButtonStory.tsx)

[Demo](http://aries.glints.design/?path=/story/general--button)

### 3. Run Tests

`yarn test` to run tests locally. We are in the midst of implementing continuous integration and deployment into this project.

### 4. Run `prettier` to format your code changes.

#### Run `prettier` automatically on save

If you are using vscode, download the [prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) extension and turn on `Editor: Format On Save`

#### Run `prettier` manually using the command line

Run this command to format all subdirectories and files in a directory:

```bash
yarn prettier --write "*src/directoryName/**/*.{tsx,ts}"
```

### 5. Fix all `typescript` or `eslint` errors/warnings before submitting a PR.

[For more information on testing](https://github.com/glints-dev/glints-aries/wiki/Testing)

## How to Publish a New Version

1. Make sure you have permission 
    - If you don't have permissions, create a [npm account](https://www.npmjs.com/) and ask [@yjwong]
2. Bump a version via `npm version [patch | minor | major]`
    - Read more about versioning on [semver.org](https://semver.org/)
3. Waiting for automatic validation & publish
    1. check if branch is v4
    2. pull the latest commit
    3. check if npm is logged in
    4. commit version change & add git tag
    5. push the git commit and tag
    6. build packages
    7. check linting
    8. check testing
    9. publish
4. Update [release notes](https://github.com/glints-dev/glints-aries/releases)
    - Please note that don't publish release notes before the packages is published, it will cause the git tag conflict.

## FAQ

### How to upgrade to the latest version of `glints-aries`

```bash
yarn upgrade glints-aries
```

For glints engineers, you can run this command on your review apps.

### How to add an icon

1. Add your icon to the [IconLibrary](https://github.com/glints-dev/glints-aries/blob/v4/src/Utils/Icon/IconLibrary.tsx) file
    - Remove all unnecessary html attributes from the `<path>` (e.g. `id`)
2. Run `yarn storybook` to check that the icon appears as expected locally
    - It runs `build:icon` which creates the icon file using the script in [generateIcons.ts](https://github.com/glints-dev/glints-aries/blob/v4/src/Utils/Icon/generateIcons.ts)
3. Follow the [How to Contribute](#How-to-Contribute) section
