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

1. Check all of the workflows of the latest merged PR are passed [here](https://github.com/glints-dev/glints-aries/actions)
2. Review the release note which created by the release drafter
3. Click the "Publish release" button below the editing release note to trigger `Publish` workflow
4. Ensure the `Publish` workflow is done [here](https://github.com/glints-dev/glints-aries/actions?query=workflow%3APublish)
5. Check the latest npm version of glints-aries is updated [here](https://www.npmjs.com/package/glints-aries)

## FAQ

### How to upgrade to the latest version of `glints-aries`

```bash
yarn upgrade glints-aries@version
```

For glints engineers, you can run this command on your review apps.

### How to add an icon

1. Add your icon to the [IconLibrary](https://github.com/glints-dev/glints-aries/blob/v4/src/Utils/Icon/IconLibrary.tsx) file
    - Remove all unnecessary html attributes from the `<path>` (e.g. `id`)
2. Run `yarn storybook` to check that the icon appears as expected locally
    - It runs `build:icon` which creates the icon file using the script in [generateIcons.ts](https://github.com/glints-dev/glints-aries/blob/v4/src/Utils/Icon/generateIcons.ts)
    - The new Icon will be automatically exported at `src/index.ts`, please remember to commit that line of code change in your PR.
3. Follow the [How to Contribute](#How-to-Contribute) section