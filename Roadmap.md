# Roadmap
This roadmap is a living document, and the priorities listed may change, but its main purpose is to provide an indication of our future plans for Glints Aries. 

Created with reference to [Material-UI](https://material-ui.com/discover-more/roadmap/).

## Methodology
Glints Aries is developer driven - issues that resonate most with our developers at Glints get the most attention. Please create or upvote the issues you are most interested in.

## Priorities
Here are our top priorities:

1. **More components**. We aim to develop the full range of components required for our front end use-cases at Glints. However, developing a full-fledged component takes a considerable amount of time. The strategy we adopt is as follows:
* Identify commonly used components. We do so by conducting quarterly developer surveys/interviews, searching on  [sourcegraph](https://sourcegraph.glintsintern.com/search) (in particular the shared `components` folder in each of our codebases), and relying on our own developers to highlight such components to our maintainers.
* Prioritize the creation of these components. Some heuristics we use are the _re-usability_, the _complexity_, and the _availability_ (on third-party packages) of the component. Components with high re-usability, high complexity, and/or low availability will be prioritized.

2. **More intuitive APIs**. Components should be designed with APIs that are intuitive to the developer. The key principles to abide by are _composability_ (can be assembled in various combinations), _flexibility_ (able to serve a range of common use-cases) and _customizability_ (can be adapted to suit specific use-cases). It is also good to refer to components by well known libraries such as Material-UI or Ant Design and replicate their APIs if they are suitable.

3. **Better styling customization**. Currently, it is difficult to customize the styling of our components without using `styled-components`. To solve this, we plan on passing a `classes` object to each component to enable developers to easily customize styling (this is similar to the [Material-UI approach](https://material-ui.com/customization/components/#overriding-styles-with-classes)).

4. **Better documentation**. This falls into two broad categories:

    a. Docs for developers
    * Add [Knobs](https://github.com/storybookjs/storybook/tree/master/addons/knobs) to allow developers to edit props dynamically on Storybook
    * Show all possible variants or states of the component on Storybook
    * Update any unclear prop definitions
    * Add a "When To Use" section similar to [antd](https://ant.design/components/dropdown/#When-To-Use)
    * Include complete code examples (refer to `Usage` in [Typography](http://aries.glints.design/?path=/story/general--typography))
    * Create a changelog to reflect any changes

    b. Docs for contributors
    * Create a Pull Request template with a code review checklist
    * Update component design [guidelines](https://github.com/glints-dev/glints-aries#what-is-component) to be more comprehensive
    * Document the process for publishing a new version

5. **100% Test Coverage**. New components should have unit test written by default and tests for existing components will be added incrementally. 

6. **Accessibility**. Similar to our approach to achieving 100% test coverage - new components should have accessibility built in by default and existing components will be made accessible incrementally. The 3 measures of accessibility we will use are Focus indicator, Contrast ratio and WAI-ARIA compliance as mentioned in [this article](https://darekkay.com/blog/accessible-ui-frameworks/).

7. **Others**. Anything that impacts developers or contributors that does not fall into the above categories.
    * Automatic version bumping using `mversion` 
