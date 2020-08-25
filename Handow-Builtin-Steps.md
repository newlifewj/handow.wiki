Handow provides a set of steps for normal testing reuirements. It is possible to create test projects totally depending on the built-in steps library. In this case, users can finish their test without writing any code.

All the built-in steps are defined in **_/steps/acts.step.js_** and **_/steps/facts.step.js_** of the Handow package. You can use the **STEPS** panel in the **Editor** dashboard to explore all available steps if you have installed **Handow SHM**.

### Act Steps

All **Given** and **When** statements can invoke these actions.

+ __When I go to url__ - Open or navigate browser to a view specified by URL address
+ _When I click selector/xpath_ - Click any element in current view, the element is specified by selector or xpath
+ _When I wait selector/xpath is displayed_ - 
+ _When I wait seconds_ - Just wait specified seconds to keep sync with the browser

### Fact Steps