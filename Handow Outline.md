Testing would never be too much for any robust software. The issue is we don't afford many in our busy developing sprint. If I had to choose one and only one implementing to my project, the first thinking is an **E2E type UAT**. The reason is simple, **End-To-End** test can cover the whole application and the **User Acceptance Test (UAT)** is usually the customer's requirement.

Handow (together with its extension - SHM Server) is a tool to generate E2E test projects towards web UI or API. It follows the BDD testing convention with some sugar features to make things easy.

+ With built-in steps library, developers can generate robust stories without coding (or just need a little bit JavaScript code).
+ Enhanced parameters, looping and runtime conditions control to make simple story take heavy work.
+ Multi-workers run stories in parallel, go through test cases quickly.
+ Grganize test suites with plan and stages, schedule test-tasks flexibly with various running mode.
+ Built-in SPA renderer for report presenting, history tracing and trouble shooting.
+ Online running control and real time monitor.
+ Built-in Editor for stories, plans and parameters developing and maintenance.

Please try the [Handow-seed project](https://github.com/newlifewj/handow-seed) for more details. Now we will go into some basic concepts and internal mechanisms of Handow to see how it is working.

### Story, Scenario and Step

This is a story - the test unit consumed by Handow. It a _.feature_ file composed with literal statements in Gherkin syntax.

```gherkin
    @scenario: Start google search feature testing
    Given I open url {ur: "Google_URL"}
    Then I can see it {selector: "Google_Search_Page"}
    And I can see it {selector: "Google_Search_Input"}
    @parameters: [
        {
            Google_URL: "https://www.google.com/",
            Google_Search_Page: "#searchform",
            Google_Search_Input: "#googl-search-form-input"
        }
    ]

    @scenario: Enter keyword and do search, see GitHub on Wikipedia in the 1st search page 
    When I enter text {text: "Search_Keyword"} to it {selector: "Google_Search_Input"}
    And I strike key {key: "Return_Keyboard"}
    And I wait all xhr requests finished
    Then I can see text {text: "Rank_Item"}
    @parameters: [
        {
            Search_Keyword: "github wiki",
            Google_Search_Input: "#googl-search-form-input",
            Return_Keyboard: "RETURN",
            Rank_Item: "GitHub - Wikipedia"
        }
    ]
```

#### Scenario (Phase)

Usually a story is a test suite to verify a small feature of the application. We create multiple stories (_.feature_ files) to cover all testing features and make Handow run them under chontrol. According to the complexity of the feature, a story includes more or less blocks to interact with the browser and verify what is happening. We call the block in s story as a **scenario** or **phase**.

It is mandatory to annotate a scenario with the **@scenario: \[label\]** line, the **@parameters: [{ ... }}** is optional to end a scenario. The main part of a scenario is browser interacting **statements** (started with **Given**, **When**, **Then**, **And** keywords).

All the statements fall into 2 categories: **Actions** handling the browser and **Verifications** checking current bowser states. All action statements **MUST** be on the top of all verification statements. This is another mandatory rule in Handow story. It is obviously IN users ecperiences, e.g., you cannot test the searching result before you enter keyword to searchbar and then click the search button.

We will see there are 2 keywords for action statements - **Given** and **When**, and we call them as "Given-scenario" or "When-scenario" respectively. A story **MUST** start with the **ONLY** Given-scenario, that is mandatory too for Handow stories. The verification statements always start with **Then** keyword. The grammatical **And** stands for the nearest keyword before it. 

Handow always run the scenarios in a story and statements in a scenario sequentially.

#### Step (Act and Fact)

We call a statement in a scenarioy as a **Step**, so we have known there are **Given-steps**, **When-steps** and **Then-steps** in Handow stories.  All the **Given-steps** and **When-steps** are actions on browser, so we call them as "Act Steps" or just **act**. As for the the **Then-steps** - the verification statements, we call them as "Fact steps" or simply **fact**.

As a matter of fact, a step statement is no more than a literal template refer to a JavaScript function interacting to browser with Puppeteer APIs. The step functions are invoked one by one when Handow run the story. For example, here is an **act** defined in Handow built-in steps:

```js
// Link the step label with a function, mostly the function will call Puppeteer APIs to interact with browsers
When("I click it {selector}", async (selector) => {
    await page.waitForSelector(selector, { visible: true, timeout: 1000 });
    const elements = await page.$$(selector);
    page.evaluate( el => el.click(), elements[0] );
});
```

#### Built-in steps library

Although the [Puppeteer](https://pptr.dev/) is handy to access browsers, but it's still a challenge for developers not familiar with JavaScript and Puppeteer APIs. Fortunately the number of browser interactions are limited, so the **Handow** can provide a steps-library covering the often used steps. Developers needn't write any code if they make test stories basing on the built-in steps.

In order to make the built-in library could be reused by different applications, the steps are parameterized with general labels. For example, the **fact** step to verify element content is reusable after passing revelant parameters.

```js
// Pass parameters (selector, test) relevent to the testing UI
Then("I can see it {selector} is showing text {text}", async (selector, text) => {
    const _text = await page.$eval(selector, (el) => el.innerText);
    expect(_text).toBe(text);
});
```

#### Parameters and looping

The parameters instantiate the steps and adapt them working in different test projects. We can defined parameters in 3 scopes:

+ **Global scope** - parameters defined in the param files (_\[prameter-name\].params.js_). The parameters in a specified params files could be refered by all stories in current running (See "globalParams" config in **Plan** section).
+ **Story scope** - parameters defined in the **_@parameters_** object declared under the **Given scenario**. The parameters in story-scope can override the parameter defined in _.params.js_ if they have same key. All scenarios of a story can access the story-scope parameters. 
+ **Scenario-scope** - parameters in the **_@parameters_** object declared under any **When scenario**. The parameters in scenario-scope can override the parameter defined in story-scope or global-scope if they have same key. Only the steps in same scenario can access the scenario-scope parameters. 

There are some limitations for the Handow parameters:

+ Parameters in the **_@parameters_** object (story or scenario scope parameters) must the plain k-v pairs (with primary value, e.g. String, Number or Boolean).
+ The **_@parameters_** (story or scenario scope parameters) could be a **flat** k-v object or an array of **flat** k-v objects.
+ The (_\[prameter-name\].params.js_) must be a **flat** k-v object, but the parameter value could a primary value, object or array.

For example:

```gherkin
    @scenario: Open an URL
    Given I open url {ur: "Home_URL"}
    Then I can see it {selector: "Welcome_Bar"} is displayed
    @parameters: [
        {
            Welcome_Bar: "#starting_welcome_bar"
        }
    ]

    @scenario: Echo to the welcome message and then redirect to my account
    When I click it {selector: "Welcome_Bar"}
    And I wait seconds {seconds: "Open_Account_Time"}
    Then I see the address is url {url: "Account_URL"}
    @parameters: [
        {
            Open_Account_Time: 3
        }
    ]
```

The "*Home_URL*" and "*Account_URL*" parameters are defined in global scope, we cannot see them in the story. The "*Welcome_Bar*" is defined in **Given-scenario**, so it is available in whole story, however, the "*Open_Account_Time*" is a scenario-scope parameter just for its scenario.

We can see the type of the story or scenario scope parameter is Array. Handow can loop the relevant block with different parameters by iterating the array. The story scope parameters (the parameter array under **Given scenario**) will loop the whole story, and the scenario scope parameters will loop the scenario respectively. For example, this scenario will run 2 times to test clicking different buttons and verify relevant warnings:

```gherkin
@scenario: Red and Green button clicking
When I click it {selector: "Color_Button"}
Then I can see text {text: "Color_Warning"}
@parameters: [
    {
        Color_Button: "#color-btn-red",
        Color_Warning: "Red color choosed"
    },
    {
        Color_Button: "#color-btn-green",
        Color_Warning: "Green color choosed"
    }
]
```

#### Conditional scenario and step

Iterating stories or scenarios to reuse them is good to keep the test source clean and elegant. But not all of them are capable to loop unless adding extra conditions. Handow provide **skip** syntax to resolve conditions in runtime, so that developers can implement looping easily on both stories and scenarios.

The _"@skip(Condition_Expression)"_ annotation could be defined above a scenario or appended to a step. The scenarion or step will be ignored when the condition expression is evaluated **true** on the runtime context with parameters in scope. For example:

```gherkin
@scenario: Red and Green button clicking
When I click it {selector: "Color_Button"}
Then I can see text {text: "Color_Warning"}
# The step is skipped when click the green button
And I can see text (text: "Color_Alarm")  @skip: ("#color-btn-green"==this.Color_Button)
@parameters: [
    {
        Color_Button: "#color-btn-red",
        Color_Warning: "Red color choosed",
        Color_Alarm: "Do Not Choose Red Button Again!"
    },
    {
        Color_Button: "#color-btn-green",
        Color_Warning: "Green color choosed"
    }
]

# The whole scenario is skipped if current user is ADMIN_ROLE
@skip: ("ADMIN_ROLE"===this.Login_Role)
@scenario: Price is not showing to users other than ADMIN_ROLE
When I click it {selector: "Show_Price"}
Then I can see it {selector: "Forbidden_Warning"} is showing content {content: "Forbidden_Message}"
@parameters: [{
    Show_Price: "#price-toggle-button",
    Forbidden_Warning: "#forbidden-message-bar",
    Forbidden_Message: "Only admin can access the price"
}]
```

#### Switch parameters set

Some parameters should be switched in different running. For example, the URLs are changing if you run the test on your application deployed to different servers. Those parameters should be declared in _.params.js_ file to avoid to maintain the plans or stories. We can define a params file with isomorphic parameters data for each situation, and copy one to the global parameter path manually or by pipeline.

Refer [handow-seed](https://github.com/newlifewj/handow-seed) to see the demo project, or you can do this by other ways.

### Plan

Handow use **plan** to encapsulate multiple stories as a testing task, so that the **Handow Runner** can run it with control. The **plan** is just simple JSON file (_\[plan-name\].plan.json_), for example:

```json
{
    "title": "<plan-title>",
    "stages": [
        {
            "stage": "<stage1-title>",
            "description": "The first stage, env testing, preset ...",
            "stories": [ "story1", "story2", "story3", ... ]
        },
        {
            "stage": "<stage2-title>",
            "description": "The 2nd stage, API test, local storage test ...",
            "stories": [ "story2", "story15", ... ]
        },
        ...
    ],
    "config": {
        "workers": 3,
        "globalParams": "project/prodParams"
        ...
    }
}
```

The **plan** file is the task description.

+ Define the labels and other literal stuffs showing in report.
+ Define the stages to run story groups sequentially.
+ Define stories running parallelly in each stage.
+ Define the custom config properties.

We can make various **plan** basing on the same test stories set to meet different requirements. For example, we choose some stories and make a **plan** as _MainFeatures.plan.json_, or a plan for all secure operations as _SecureFeatures.plan.json_ ...

#### Stage

The executing order is important because of the causal relatiionship and data dependency. For example, you cannot test user's profile before passing through the authentication process. Handow always run the steps and scenarios in a story by order. As for stories, we hope the stories are totally independent testing units and we can pick any groups and run them orderlessly. However, it is really hard to create test stories like this. We do our best to designe independent stories, and aslo maintain the running order if we couldn't make it. 

The **plan** can set the stories running order by **stages**, Handow always run the stages of a plan (story groups) in sequential. For example, you can put the _Authentication.feature_ story in the 1st stage, so all stories in the following stages will run after it finished.

Sequential is matters, but if possible, we prefer running stories in parallel to save time. Actually the main purpose of **stage** is for parallel running, all stories in same stage could be executed concurrently. 

> Stories couldn't be duplicated in a stage, but same story can exist in different stages.

#### Workers for parallel running

If stories could be executed orderlessly, we can put them to one stage in a plan. Handow will call multiple workers run them in the meantime with different browser contexts. The number of workers for parallel running is configurable.

> More workers doesn't always mean more efficiency, because the browser contexts also consume resources and slow down the test running. Handow set 4 workers in built-in configuration, users can change it per plan scope.

#### Custom configuration

The "_config_" property in the **plan** can override existing configurations to adjust Handow runner on current plan. ([default configuration](http://www.handow.org/documents/Handow_Config)).

### Test records and report renderer

Handow can maintain test history and render the test data into visual report. Before running a test plan, Handow will archive existing test data to **archives/** as history record. Along with the plan running, Handow generates record files as latest test data, and the current test report is displayed once after the plan finished.

Handow use a static renderer (a SPA app) to present reports. The renderer is embedded into the _index.html_ of each test record. Users can deploy test records as static website. [DEMO Report](http://www.handow.org/assets/reports/form/index.html).

Recommend using [Handow-SHM](http://www.handow.org/documents/HandbookSHM) to manage Handow and view the reports.

#### Step references and labels in report

Developers **MUST** create stories or write custom steps recognized by Handow. It is important to know how Hanow link statements with the step functions, and how the statements and parameters are presented in report. Here is an example to show the relationships:

```gherkin
# args: selector, content
# params: Submit_Button, Message_Bar, Success_Message
# param-values: "#user-edit-submit", "#message-bar", "Congratulations, you have submitted data successfully!"
@scenario: Submit updating user instance
When I click it {selector: "Submit_Button"}
Then I can see it {selector: "Meaasge_Bar"} is showing content {content: "Success_Message"}
@parameters: [{
    Submit_Button: "#user-edit-submit",
    Message_Bar: "#message-bar",
    Success_Message: "Congratulations, you have submitted data successfully!"
}]
```

The **When** and **Then** statements will link to the relevant **act** and **fact** steps with literal pattern and args:

```js
// the act step
When("I click it {selector}", async (selector) => {
    await page.waitForSelector(selector, { visible: true, config.elementAppearTimeout });
    const elements = await page.$$(selector);
    page.evaluate( el => el.click(), elements[0] );
    config.reactTime && await page.waitFor(config.reactTime);
});

// the fact step
Then("I can see it {selector} is showing content {content}", async (selector, content) => {
    const _text = await page.$eval(selector, (el) => el.innerText);
    expect(_text).toBe(content);
});
```

The statements showing in report:

```
When I click Submit_Button
Then I can see Message_Bar is showing Success_Message
```

Or with paramwter values populated:

```
When I click Submit_Button (#user-edit-submit)
Then I can see Message_Bar (#message-bar) is showing Success_Message (Congratulations, you have submitted data successfully!)
```

**Attention:** The step arguments are replaced by parameter keys, and the 'pronoun' words (the 'it' and 'content' before the args) are removed from the report label.