Handow provides a set of steps for normal testing reuirements. It is possible to create test projects totally depending on the built-in steps library. In this case, users can finish their test without writing any code.

All the built-in steps are defined in **_/steps/acts.step.js_** and **_/steps/facts.step.js_** of the Handow package. You can use the **STEPS** panel in the **Editor** dashboard to explore all available steps if you have installed **Handow SHM**.

### Act Steps

All **Given** and **When** statements can invoke these actions.

+ **When I go to url** - Open or navigate browser to a view specified by URL address.
+ **When I reload page** - Reload current page
+ **When I navigate browser to move forward** - Browser forward
+ **When I navigate browser to move backward** - Browser backward
+ **When I click selector/xpath** - Click any element in current view, the element is specified by selector or xpath.
+ **When I focus on selector/xpath** - Focus on an input or put mouse on an element, the element is specified by selector.
+ **When I move mouse hover on selector/xpath** - Move mouse hover on the specified element.
+ **When I enter value to selector** - Type into inputs specified by selector
+ **When I select options of selector** - Dedicated to choose option for a "select" element. The "select" is specified by selector and the options are comma separated.
+ **When I press keyboard key** - Press a key in keyboard with key-code (Refer the [Keyboard Layout](https://github.com/puppeteer/puppeteer/blob/main/src/common/USKeyboardLayout.ts))
+ **When I press keyboard shortcut keys** - Press conbined shortcuts (Refer step source for details)
+ **** -
+ **** -
+ **** -
+ **** -
+ **** -
+ **** -
+ **** -
+ **** -
+ **** -
+ **** -
+ **When I wait selector/xpath is displayed** - Wait an element visible on the view, the element is specified by selector or xpath.
+ **When I wait selector/xpath is disappeared** - Wait an element invisible on the view, the element is specified by selector or xpath.
+ **When I wait seconds** - Just wait specified seconds for sync with the browser.

### Fact Steps