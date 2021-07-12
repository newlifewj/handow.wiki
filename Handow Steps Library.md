Handow provides a set of steps for normal testing reuirements. It is possible to create test projects totally depending on the built-in steps library. In this case, users can finish their test without writing any code.

All the built-in steps are defined in **_/steps/acts.step.js_** and **_/steps/facts.step.js_** of the [Handow package](https://github.com/newlifewj/handow/tree/master/lib/steps). You can use the **STEPS** panel in the **Editor** dashboard to explore all available steps if you have installed **Handow SHM**.

### Act Steps [(code reference)](https://github.com/newlifewj/handow/blob/master/lib/steps/acts.step.js)

All **Given** and **When** statements can invoke these actions.

+ **When I go to url** - Open or navigate browser to a view specified by URL address.
+ **When I reload page** - Reload current page
+ **When I navigate browser to move forward** - Browser forward
+ **When I navigate browser to move backward** - Browser backward
+ **When I click selector/xpath** - Click any element in current view, the element is specified by selector or xpath.
+ **When I focus on selector/xpath** - Focus on an input or put mouse on an element, the element is specified by selector or xpath.
+ **When I move mouse hover on selector/xpath** - Move mouse hover on the specified element.
+ **When I enter value to selector/xpath** - Type into inputs specified by selector or xpath
+ **When I select options of selector/xpath** - Dedicated to choose option for a "select" element. The "select" is specified by selector or xpath and the options are comma separated.
+ **When I click selector/xpath and choose the files paths** - Click the upload button and select local files by path to upload.
+ **When I press keyboard key** - Press a key in keyboard with key-code (Refer the [Keyboard Layout](https://github.com/puppeteer/puppeteer/blob/main/src/common/USKeyboardLayout.ts))
+ **When I press keyboard shortcut keys** - Press conbined shortcuts (Refer step source for details)
+ **When I set cookies to current page** - Set cookies to current browser context, the cookies is an array of cookie object.
+ **When I send request xhr** - Send XHR request from testing context directly (Refer [axios request config](https://www.npmjs.com/package/axios#request-config) for xhr format)
+ **When I wait url is sent with method** - Wait a request with specific url and method is sent from current page.
+ **When I wait url is responsed with http status** - wait a request url sent from current page is responsed with definite Http status.
+ **When I wait all pending requests resolved** - Wait all reuests in current browser context are resolved.
+ **When I wait all pending requests resolved in seconds** - Wait all reuests in current browser context are resolved in given seconds, throw an exception to break test in case of timeout.
+ **When I wait selector/xpath is displayed** - Wait an element visible on the view, the element is specified by selector or xpath.
+ **When I wait selector/xpath is disappeared** - Wait an element invisible on the view, the element is specified by selector or xpath.
+ **When I wait seconds** - Just wait specified seconds for sync with the browser.
+ **When I do nothing** - fake step
+ **When I continue** - grammatic step

### Fact Steps [(code reference)](https://github.com/newlifewj/handow/blob/master/lib/steps/facts.step.js)

The **Then** statements can invoke these verifications

+ **Then I varify selector/xpath exist** - Verify specified elements exist in current page, no matter visible or not.
+ **Then I can see selector/xpath is displayed** - Verify an element is displayed or not.
+ **Then I do not see selector/xpath is displayed** - Verify specified element doesn't exist or undisplayed (NOT FOR CONTENT EMPTY)
+ **Then I can see selector/xpath is showing text** - Verify the text content of a specified element. 
+ **Then I verify selector/xpath contains html** - Verify the element contains given HTML snippet, no matter it is visible or not.
+ **Then I can see number items of selector/xpath** - Verify given number items of specified elements exist in current page.
+ **Then I can see selector/xpath is enabled** - Verify a specified interactable element is enabled or not.
+ **Then I can see selector/xpath is disabled** - Verify a specified interactable element is disabled or not.
+ **Then I can see the input selector/xpath value is text** - Verify the value of an input element.
+ **Then I can see selector/xpath sorted by order** - verify a group of elements are sorted with specific order.
+ **Then I see the address is url** - Verify the URL in browser address bar.
+ **Then I verify the cookies exist** - Verify if cookies existed in current page. (cookie names are separated with ',')
+ **Then the cookie with value available in current page** - Verify a specific cookie exist and with given value.
+ **Then I received response with HTTP status** - Verify the response status of the XHR request sent from testing context.
+ **Then I received response with data** - Verify the response data for the XHR request sent from testing context. Here it verify is the given data could be parsed from response instead of equal matching.
+ **Then I can see the new window url opened** - Verify a new tab (or window) is opened with specific URL.
+ **Then I verify the property name of selector is value** - Verify a DOM property of the specified element.
+ **Then I verify the active style of selector is value** - Verify the active style item of the specified element, the computed style could be element native style or from CSS file.
+ **Then I am okay** - fake step

<hr>

There could be some new steps not included in the list. Developers will find more custom steps in the [handow-seed](https://github.com/newlifewj/handow-seed) project.
