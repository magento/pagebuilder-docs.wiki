## MFTF CR Checklist
* Could test be moved to integration?
* Are there changes in CR that indicate integration tests should be added but are missing
* Are the changes that were made necessary or could existing test code be reused?
* Check all new action groups, sections, elements, tests, pages to make sure no static check failures in mftf.log
* Pull branch locally and run new tests to verify
  * Tests pass
  * No deprecation warnings in terminal output
  * Test executes the correct functional steps in scope of bug/story
* Test code changes are in correct module
* No BICs
* All action groups contain description annotation
* 100% action groups on tests (or as close as possible)
* Action groups are written in a reusable fashion
* No comment actions
* Inline comments to describe what test is about to do
* Createdata when possible (avoid creating data in UI unless test specifically needs to)
* Delete all created data in after block
* MagentoCLI for config changes (avoid config changes in UI unless test specifically needs to)
* Revert all config changes in after block
* Annotations
  * Descriptive test description, title, name
  * Meaningful stories annotation
  * Correct severity
  * Appropriate groups (important to determine if test is in a suite or not)
* Descriptive stepKeys
* Selectors always reference elements (no hard coded selectors in action groups or test cases)
* Parameterize section elements when possible
* Always wait for element before interaction (like click) (unless specifically should not). Especially in action group
* Always waitForPageLoad proper wait based action after executing something that triggers page load or DOM manipulation
* Same object name as file name

## MFTF Wiki Screenshots
![David's Notes](https://user-images.githubusercontent.com/34613713/85888085-84e4c880-b7ae-11ea-890d-11f98f81a646.png)
![Alex's Notes](https://user-images.githubusercontent.com/34613713/85888081-81514180-b7ae-11ea-989a-e91e2184c232.png)
![Alex's Notes 2](https://user-images.githubusercontent.com/34613713/85887984-57981a80-b7ae-11ea-92ae-791773d89d9a.png)

## Resources
* [MFTF BIC Policy](https://github.com/magento/architecture/blob/master/design-documents/testing/functional/versioning-and-backward-compatibility-policy.md)
* [MFTF Coding Standards](https://devdocs.magento.com/guides/v2.4/coding-standards/technical-guidelines.html#113-functional-testing)