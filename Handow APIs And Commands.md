Assuming you have cloned the **handow** project, created a main test application and installed local handow project as a Node.js module, then you can try Handow CLI and APIs.

[Run local handow sorce code as a module in a main application](https://github.com/newlifewj/handow/tree/master/_testApp)

## Handow CLI

Run commands in the root path of the main test application.

You can run handow with NPM scripts. There are some tasks defined in the _package.json_ already, you can add more. [Run demo commands with NPM](https://github.com/newlifewj/handow/tree/master/_testApp#verify-handow-under-mainapp)

You can also use package runner **npx** run Handow CLI, for example:

```bash
# Output handow help
$ npx handow --help

# Ran a plan
$ npx handow --plan project/TestPlan
```


## Handow APIs

The _\_handow.js_ is the APIs factory.

+ **buildStep(_string_ stepsPath)** - build all _.step.js_ files and integrate all step function to the bundle files.
+ **parseStories(_string_ storiesPath)** - parse one specific story or all stories in specific folder, the .json story objects are generated in same path.
+ **buildTree(_object_ plan)** - Buld a plan to a graphic tree, the _\[plan\].tree.json_ file is generated.
+ **runStory(_string_ storyPath)** - Run a story by specify its full path, report is generated.
+ **runPlan(_string_ planPath)** - Run a plan by specify its full path, report is generated.
+ **stop()** - Force quit handow running, no report generated.

For example:

```js
const handow = require('handow');
const fooPlan = `${__dirname}/project/plan/myPlan`;

await handow.runPlan(fooPlan, 4);
```


