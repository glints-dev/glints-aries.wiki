1. Add your icon to the [IconLibrary](https://github.com/glints-dev/glints-aries/blob/v4/src/Utils/Icon/IconLibrary.tsx) file
    - Remove all unnecessary html attributes from the `<path>` (e.g. `id`)
2. Run `yarn build:icon` and then `yarn storybook` to check that the icon appears as expected locally
    - `build:icon` which creates the icon file using the script in [generateIcons.ts](https://github.com/glints-dev/glints-aries/blob/v4/src/Utils/Icon/generateIcons.ts)
    - The new Icon will be automatically exported at `src/index.ts`, please remember to commit that line of code change in your PR.
    - Check if the `svg` content is centered.
      - correct sample: 

      ![Screen Shot 2020-07-06 at 3 45 09 PM](https://user-images.githubusercontent.com/13249748/86568600-b07e6480-bf9f-11ea-8c29-74ed9f2c7480.png)

      - wrong sample:

      ![Screen Shot 2020-07-06 at 3 40 04 PM](https://user-images.githubusercontent.com/13249748/86568472-7f059900-bf9f-11ea-99d7-2be7b8597f14.png)
   
3. Follow the [How to Contribute](#How-to-Contribute) section 