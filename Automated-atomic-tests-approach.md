

## Overview
_An automated atomic test (AAT) is one that tests only a single feature or component. AAT have very few UI interactions and typically touch a maximum of two screens. The “typical” UI end-to-end tests break the AAT pattern._

_AATs meet several requirements of good tests as specified by Kent Beck_
 _- Isolated_
 _- Composable_
 _- Fast_

[Top 17 Automated Testing Best Practices (Supported By Data)](https://ultimateqa.com/automation-patterns-antipatterns#Best_Practice_Tests_Should_Be_Atomic) - Nikolay Advolodkin 

To achieve it you may want to even test your UI components directly 

_Unlike end-to-end tests, tests for individual UI components don’t require a backend server or the entire app to be rendered. Instead, these  tests run in the same self-contained environment and take a similar amount of time to execute as unit tests that just execute the underlying event handlers directly_
[Google Testing Blog: Testing on the Toilet: Testing UI Logic? Follow the User!](https://testing.googleblog.com/2020/10/testing-on-toilet-testing-ui-logic.html) - Carlos Israel Ortiz García

## Examples

Consider testing project search functionality in https://pypi.org  (lets assume that creating unit or/and integration tests is much costly for whatever reasons).

Traditional E2E test may looks like:
- Open https://pypi.org
- Search for “Selenium”
- Assert it is the first project in the list on search result page
- Click on it
- Assert “Selenium” project details exist 

Following AAT approach we need to create three tests at least:
- Ensure search for “Selenium” opens appropriate search url
  - Open https://pypi.org
  - Search for “selenium”
  - assert appropriate search url opens (i.e. https://pypi.org/search/?q=selenium)
- Ensure search results has “selenium” project as the first item 
  - Open https://pypi.org/search/?q=selenium, 
  - Assert Selenium is the first project in the search result
  - Assert proper href to selenium project is exist (i.e. https://pypi.org/project/selenium/)
    - _Any <a> tag in HTML is clickable you don’t need to test it by real clicking_
- Ensure project url opens  appropriate project details
  - Open https://pypi.org/project/selenium/
  - Assert “Selenium” project header exists 

You may want to check if other projects in search results are relevant or check more details on the project page also. However, the main point is that you need more small tests. They start to look like unit tests and follow the Single Responsibility Principle more.

See code examples here:
- https://github.com/karayur/design-patterns-web-test-automation/blob/main/tests/search_test.py
- https://github.com/karayur/design-patterns-web-test-automation/blob/main/tests/project_test.py