Handow provides built-in steps to help users scaffold stories for common test requirements. As for the special requirements beyond the coverage, users have to add custom steps. The custome step functions should be added to _\[project-root\]/steps/actSteps.step.js_ and _\[project-root\]/steps/factSteps.step.js_ for actions and verification respectively. Custom steps **MUST** obey the Handow step template, otherwise Handow engine cannot compile and execute them.


## Action steps - actSteps.step.js

The _"/project/steps/actSteps.step.js"_ file exists already when you create you test project by clone **handow-seed**. Developers need add this file manually when they scaffold project manually, it is recommended to design the project path tree by following **handow-seed** project.

```js
"use strict";
/* These keywords and varible are injected by build engine, they are available in all step functions */
let Given, When, browser, page, config;

/* Optionally import additional dependencies required in steps, e.g. */
const fs = require('fs');

// ToDo - Add custom action steps ...
```

The empty _actSteps.step.js_ file is simple, just 5 variables are required to be declared. These variable will be instantiate in run time by Handow **stepRunner**. So the step functions inside can access them in code.

+ **Given** and **When** - The Gherkin syntax keywords used to specify the step type. They are exactly same in step definition. That means any **Given** step could be invoked by **When** statements, and vice versa. So we just need define **When** (or **Given**) steps.
+ **browser** - The _browserContext_ object currently [Playwright Browser Context](https://playwright.dev/docs/api/class-browsercontext/). It could be get form current page obvject by _page.context()_.
+ **page** - The _page_ object currently [Playwright Page](https://playwright.dev/docs/api/class-page).
+ **config** - The computed Handow config object currently.

### An action step example

As an example, we can add a custome action.

```js
"use strict";
/* These keywords and varible are injected by build engine, they are available in all step functions */
let Given, When, browser, page, config;

/* An action to enter text to a form input box */
When("I type text {value} to box {selector}", async (value, selector) => {
    // The step function body, coding with Playwright node.js APIs
    await page.waitForSelector(selector, { state: "visible", timeout: config.elementAppearTimeout });
    const elements = await page.$$(selector);
    await elements[0].evaluate( el => el.focus() );
    await elements[0].evaluate( el => (el.value = "") );
    await elements[0].type(value, { delay: 50 });
    await elements[0].evaluate( el => el.blur() );
});
```
### Action step specification

From that example, we can see an action step is composed by these factors:

+ The **When** or **Given** keyword to define action
+ The step label including arguments, e.g. "I type text {value} to box {selector}".
+ The step function and arguments, the argument names and order must match them in the label.
+ The function body, it is the major part of the step to perform expected operations. You can lean how to access Playwright APIs by reading its documents, or just simulate the built-in steps in Handow.
+ The exceptions form an action step will make it failed (broken), and the error message will show in report

### How Handow process custom steps

Handow compile built-in and custom steps together into _stepBundles/actsBundle,js_ and _stepBundles/factsBundle,js_. The custom steps have high priority, they will override built-in steps if they are same type, same label and with same arguments. 

## Verification steps - factSteps.step.js

The _"/project/steps/factSteps.step.js"_ file exists already when you create you test project by clone **handow-seed**. Developers need add this file manually when they scaffold project manually, it is recommended to design the project path tree by following **handow-seed** project.

```js
"use strict";
/* These keywords and varible are injected by build engine, they are available in all step functions */
let Then, browser, page, config;

/* Optionally import additional dependencies required in steps, e.g. */
const expect = require('expect');

// ToDo - Add custom action steps ...
```

Except the Gherkin keyword **Then**, the verfication (fact) steps are same as actions. For example:

```js
"use strict";
/* These keywords and varible are injected by build engine, they are available in all step functions */
let Then, browser, page, config;
const expect = require('expect');   // Steps implement "expect" expression to verify criterias

/* A fact step to verify the value of an input box */
Then("I verify the input {selector} with value {text}", async (selector, text) => {
    await page.waitForSelector(selector, { state: "visible", timeout: config.elementAppearTimeout });
    const _value = await page.$eval(selector, (el) => el.value);

    expect(_value.trim()).toBe(text.trim());
});
```

## 3rd-party step libraries

(No available now)
