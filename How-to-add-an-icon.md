1. Add your icon to the [IconLibrary](https://github.com/glints-dev/glints-aries/blob/v4/src/Utils/Icon/IconLibrary.tsx) file
    - Remove all unnecessary html attributes from the `<path>` (e.g. `id`)
2. Run `yarn storybook` to check that the icon appears as expected locally
    - It runs `build:icon` which creates the icon file using the script in [generateIcons.ts](https://github.com/glints-dev/glints-aries/blob/v4/src/Utils/Icon/generateIcons.ts)
    - The new Icon will be automatically exported at `src/index.ts`, please remember to commit that line of code change in your PR.
3. Follow the [How to Contribute](#How-to-Contribute) section