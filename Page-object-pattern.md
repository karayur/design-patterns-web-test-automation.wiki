## Overview
_Page objects are a classic example of encapsulation - they hide the details of the UI structure and widgetry from other components (the tests)._
[PageObject](https://martinfowler.com/bliki/PageObject.html) - Martin Fowler

_- The public methods represent the services that the page offers_
_- Try not to expose the internals of the page_
_- Generally don't make assertions_
_- Methods return other PageObjects_
_- Need not represent an entire page_
_- Different results for the same action are modelled as different methods_
Page Objects recommendations summary from https://github.com/SeleniumHQ/selenium/wiki/PageObjects

From the other hand ...
  _... However some practitioners prefer that page objects return some generic browser context, and the tests control which page objects to build on top of that context based on the flow of the test (particularly conditional flows). Their preference is based on the fact that the test script knows what pages are expected next and this knowledge doesn't need to be duplicated in the page objects themselves._
[PageObject](https://martinfowler.com/bliki/PageObject.html) - Martin Fowler

So choose your own approach
  
## Examples

Just for example I chose several Page Objects (you better think about them as panel objects or components) from pypi.org and group them in four groups
- Navigation - everything related to header and footer panels on almost every page 
- Project - related to project description and navigation (e.g. https://pypi.org/project/selenium/).
- Search - everything related to search
- Login & Register - are quite similar staff put at one file 

As a result I got next PageObject files structure:
  
![unnamed (2)](https://user-images.githubusercontent.com/1383933/142002660-3f45b192-809d-4a74-8936-96781cfb2d2f.png)

See all pages here: https://github.com/karayur/design-patterns-web-test-automation/tree/main/pages
  
  
### Page object pattern and mixins
  
[Login](https://pypi.org/account/login/) and [Register](https://pypi.org/account/register/) pages have similar elements and behabior (password field, show password checkbox, usename field)
  
![Login](https://user-images.githubusercontent.com/1383933/142005912-194021cc-c63d-4e9b-ad59-f62de5d97322.png)
![Register](https://user-images.githubusercontent.com/1383933/142005932-77f81d1b-e1b4-4311-ab9e-32b516f3f6ba.png)

There are several ways to address it in a DRY way. 
Here example with mixin: 
  
https://github.com/karayur/design-patterns-web-test-automation/blob/main/pages/login_register.py

### The same mixins and structural subtyping using Protocol 
  
https://mypy.readthedocs.io/en/latest/more_types.html#mixin-classes

See example (WIP)
https://github.com/karayur/design-patterns-web-test-automation/blob/main/pages/user_password_show_mixin.py  