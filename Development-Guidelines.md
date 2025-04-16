# Unit Tests


Every developer is responsible for writing their own unit tests for any new feature or module they contribute. These tests must be implemented at the time of development, preferably before the feature of fix is started — not written retroactively once development is complete — and are expected to be included in the same pull request as the relevant feature or fix . This is to ensure that the feature or fix works as expected and that quality is a key consideration during development. 

Unit tests should cover both expected and edge case inputs, ensuring that individual functions or methods behave as intended in isolation. QA will play an active role in reviewing the unit tests and evaluating their breadth. Tests will be automatically rejected if they do not achieve a baseline coverage as part of the pull request review process.

All unit tests will be automatically run as part of the project’s CI/CD workflow. The fail rate of the code on its unit tests will act as a strict gate: any pull request that fails unit tests, or causes the overall test suite to fall below the minimum accepted coverage threshold, will be blocked from merging until resolved.

Developers are also expected to update tests if any logic changes or functionality is refactored to ensure test debt does not accrue unnoticed.

 The minimum test coverage percentage is yet to be decided, as is the definition of what constitutes a unit or module, but these should be confirmed once our tech stack is chosen. Coverage will be assessed per unit.

## Rust (Backend)

### Background
We will be using Rust's built-in testing framework (provided by ```cargo test```) for unit testing our rust code. Rust unit-tests are written in the same file as they are testing, albeit contained within their own tests module annotated with a ```#[cfg(test)]``` attribute. This annotation will ensure they are only built when running tests, not in release.

Within each testing module, test functions will be annotated with the ```#[test]``` attribute, which tells the compiler that the function is a test function.

An example is shown below, which tests a simple function which adds two integers:

```rust
pub fn add(left: u64, right: u64) -> u64 {
    left + right
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn add_simple_test() {
        let result = add(2, 2);
        assert_eq!(result, 4);
    }
    #[test]
    #[should_panic]
    fn add_other_test() {
        panic!("test arbitrarily panics")
    }
}

```

Note the placement of the aforementioned attributes. Here, add() is part of the parent module, so the ```use super::*;``` imports all of the public items from the parent module to bring them into scope and allow them to be tested. Failure of tests is determined by whether or not the thread executing the test is made to panic, hence the second test will fail arbitrarily.

Rust supports a variety of macros and attributes to support the test robustness. Rust includes ```assert!```, ```assert_eq!``` and ```assert_ne!``` for the actual testing of functional correctness and the ```#[should_panic]``` attribute for testing invalid test cases. Note that the assertions include an optional final string parameter which is an error message that is displayed by the debugger upon the test failing. For example the assertion statement in the previous example may be written as ```assert_eq!(result, 4, "The result ({result}) does not equal 4");```

The ```#[should_panic]``` may take an optional ```expected``` parameter that also checks that failure message contains the expected message parameter as a substring. For example, a test preceded by ```#[should_panic(expected = "test arbitrarily panics")]``` will pass if the failure message is ```"test arbitrarily panics plus other things"```. The attribute should be between the ```#[test]``` attribute and the function signature.

Rust also supports the ```Result<T, E>``` type. Panicking is intended for situations where the state of the program is unrecoverable, so the Result type is reserved for normal error handling. It is defined as an enum as per the following:

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

Where ```Ok(T)``` and ```Err(E)``` represent success and failure respectively.  The Result type has been extended to test functions. Where a function returns a Result type, its tests should return a ```Result<(), E>```, where returning ```Ok(())``` is considered a success and returning an ```Err``` is not. This allows the use of the ```?``` operator as well for concise error propagation (please see the [following](https://stackoverflow.com/questions/42917566/what-is-this-question-mark-operator-about)). The following example is illustrative:

```rust
// A simple function that returns a Result.
fn safe_division(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("Division by zero"))
    } else {
        Ok(a / b)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    // Example test using Result.
    #[test]
    fn test_safe_division_success() -> Result<(), String> {
        let quotient = safe_division(10, 2)?;
        assert_eq!(quotient, 5, "Expected 10 / 2 to equal 5.");
        Ok(())
    }

    #[test]
    fn test_safe_division_failure() {
        let result = safe_division(10, 0);
        // Assert that the function returns an error.
        assert!(result.is_err(), "Division by zero should return an error.");
    }
}

```

In the above, the ```?``` operator signifies (if successful) the unpacking of the valid return on ```safe_division``` into result, or (if unsuccessful), that the function returns an error, automatically failing the test. The ```Ok(())``` return indicates the success of the test.  Note that a test with a Result return type may not use the ```#[should_panic]``` annotation. To assert that the test is intended to encounter an ```Err``` variant, use ```assert!(value.is_err())``` after assignment, with no ```?``` operator. 


### Conventions

For the context of this project, each function within a file constitutes a unit. Each test must be named according to the following format:

```
<fn_name>_test_<description>
```

For example:

```rust
#[test]
fn sanitise_input_test_handle_empty_string(){
    // This test checks whether the function correctly handles an empty string.
    ...
}
```

The description property of the name should be very short. Each test should be accompanied by a short comment explaining its purpose, which can capture any additional details the test name does not.


### Running Tests

To run the unit tests, simply run:

```bash
cargo test
```

and all tests in the project directory will be run. More options may be added for grant a finer control over the testing environment, for more information add the ```--help``` argument to your test call. 

## React (Frontend)

### Background
We will use Jest as the testing framework for our React frontend, alongside the React Testing Library to test React components from a user-centric perspective. Given the team's experience, this section will be less verbose. Jest allows for the efficient unit testing of JavaScript and React components by providing built-in assertions, mocking, coverage reporting, and test isolation. 

Each Jest test file will contain one or more test suites. A test suite is declared using the `describe()` function, and individual tests within a suite use the `test()` or `it()` functions.

Below is an illustrative example, testing a simple utility function that adds two integers:

```javascript
// add.js
export const add = (a, b) => a + b;

// add.test.js
import { add } from './add';

describe('add', () => {
  test('adds two positive numbers correctly', () => {
    expect(add(2, 3)).toBe(5);
  });

  test('handles negative numbers correctly', () => {
    expect(add(-2, -3)).toBe(-5);
  });
});
```

Here, `describe()` provides a readable grouping for tests related to the `add` function, and `test()` explicitly declares each test case. `expect()` contains assertions that validate the function's correctness.

Jest supports various assertion methods including, but not limited to:

- `expect(value).toBe(expected)` – Checks exact equality (primitive types).
- `expect(value).toEqual(expected)` – Checks deep equality (objects and arrays).
- `expect(value).toBeTruthy()` / `.toBeFalsy()` – Validates truthiness or falsiness.
- `expect(value).toBeDefined()` / `.toBeUndefined()` – Validates whether a value is defined or undefined.
- `expect(value).toContain(expected)` – Checks whether a string or array contains a specific value.
- `expect(value).toThrow(error)` – Asserts that a function throws an error.

One can use `.not` for negative assertions, e.g., `expect(value).not.toBe(expected)`.

Jest also allows testing asynchronous code. Asynchronous tests may use the `async`/`await` syntax or return a promise directly. For example:

```javascript
// fetchUser.js
export const fetchUser = async (id) => {
  const response = await fetch(`https://api.example.com/users/${id}`);
  return response.json();
};

// fetchUser.test.js
import { fetchUser } from './fetchUser';

describe('fetchUser', () => {
  test('fetches user data successfully', async () => {
    global.fetch = jest.fn(() =>
      Promise.resolve({
        json: () => Promise.resolve({ name: 'John Doe' }),
      })
    );

    const user = await fetchUser(1);
    expect(user).toEqual({ name: 'John Doe' });
    expect(fetch).toHaveBeenCalledWith('https://api.example.com/users/1');
  });
});
```

Unit tests for React components involve rendering the component in a virtual DOM and validating its behaviour. We can validate the behaviour by querying the virtual DOM/using Jest's DOM matcher. For example to test the following simple component:

```javascript
// src/Greeting.jsx, the example directory
import React from 'react';

export default function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

A unit test may look like this:

```javascript
// src/__tests__/Greeting.test.jsx  (filename convention can be *.test.jsx or *.spec.jsx)
import { render, screen } from '@testing-library/react';
import Greeting from '../Greeting';

test('Greeting component renders the correct text', () => {
  render(<Greeting name="Alice" />);
  // Query the DOM for an <h1> element containing "Hello, Alice!"
  const heading = screen.getByRole('heading', { name: /Hello, Alice!/i });
  expect(heading).toBeInTheDocument();  // using jest-dom matcher
});

```


Since the frontend is part of a Tauri app, it might use Tauri’s JavaScript API (for example, calling ```window.__TAURI__.invoke``` or functions from the ```@tauri-apps/api``` package to communicate with the Rust backend). These calls won’t work in a normal Jest environment because there’s no Tauri runtime in tests. As the Tauri docs state: “As your tests are executed in an isolated context, you need to mock Tauri APIs.”​. This means in your tests you should mock any Tauri-specific modules or globals. For example, if your React code imports ```invoke``` from ```@tauri-apps/api```, you can do:

```javascript
// at the top of your test file (or a __mocks__ file)
jest.mock('@tauri-apps/api', () => ({
  invoke: jest.fn().mockResolvedValue('fake response')
}));
```
This replaces ```invoke``` with a mock function that returns a promise resolving to a dummy value (“fake response”). By doing this, you can test components that call the backend without actually invoking the Rust code – you’ll verify that the component handles the response properly. We will also use this in integration tests.

### Conventions

For the context of this project, each React component or JavaScript module constitutes a unit. Each test file should follow the naming convention:

```
<component_or_module_name>.test.(js|jsx)
```

For example a `Greeting.js` component would have corresponding tests located in `Greeting.test.js`

Individual tests should carry a short nominal description as a parameter to `test()`, with a more descriptive comment attached outlining the intent of the test and any additional context.

```
<fn_or_component_name>_<test_description>
```

For example:

```javascript
test('LoginForm handles empty email', () => {
  // This test checks the component's behavior when an empty email input is provided.
});
```

Tests should ideally be written in line with the [Arrange-Act-Assert-Pattern](https://automationpanda.com/2020/07/07/arrange-act-assert-a-pattern-for-writing-good-tests/).



### Running Tests

To run the frontend unit tests using Jest, use:

```bash
npm test
```

or, if you are using Yarn:

```bash
yarn test
```

This will execute all test files matching the `.test.js` or `.test.jsx` pattern within the project. For additional options, such as test coverage reports, you may use:

```bash
npm test -- --coverage
```

or

```bash
yarn test --coverage
```

These commands provide detailed reports on test coverage.




## Integration Testing
Integration testing will be used to validate that multiple system components work together correctly as a whole. As the system architecture becomes clearer, specific integration points will be identified for priority testing. These may include user interactions such as uploading a document and receiving an anonymized version, selecting anonymization settings from the UI and seeing changes reflected in output, or sending a document to the external anonymization service and handling its return properly.

Responsibility for writing integration tests will be shared between developers and QA, depending on the component being tested. For example, integration tests that span frontend and backend behaviour may be written by frontend developers with input from QA on test cases and data, or simply in collaboration with them. These tests must be designed with repeatability in mind: wherever possible, they should not depend on live external services, and instead use mocks or stubs for APIs, such as the anonymization model (note that we are still unclear as to the access mechanism for the anonymisation model).  This ensures reliability of test results and avoids flakiness in the CI/CD pipeline. 

Like unit tests, integration tests will also be part of the automated workflow. When a PR contains code that affects multiple components or integration points, at least one relevant integration test should be included or updated, with code passing all relevant tests. CI status checks for integration tests must also pass for a PR to be merged. QA will monitor integration test coverage and maintain a list of high-priority integration flows to be continuously tested. This list will evolve as features are implemented and more complex workflows are introduced. Test environments (containers, mock services, test data) will be defined in due course as the tech stack is formally decided. 
## End-To-End Testing
Our approach to E2E testing will encompass both automated and manual testing strategies. Automated E2E tests are intended to be a part of the CI/CD pipeline, running on every pull request and at key milestones such as pre-release candidate builds. These tests should cover critical user journeys. For instance, an automated test case might involve a user accessing the application, uploading a document with varied content, triggering the anonymization process, and then verifying that the output document has all personally identifiable information (PII) properly redacted. The test should simulate user interactions with realistic data and, where applicable, interact with any external services through mock endpoints if the live service is not yet stable or available. In cases where the anonymisation model is used, the tests might initially run against a stubbed or sandbox version of the service.

Manual E2E testing will complement automated testing by allowing QA to explore scenarios that may not be easily scripted. This includes testing usability aspects, visual consistency, and error handling under unexpected conditions (e.g., uploading corrupted documents, extreme file sizes, or unsupported file formats). Manual testing sessions should be well-documented, with clear test scenarios and expected outcomes noted in our test documentation repository. Any issues found during these sessions should be recorded in GitHub issues, linked to the corresponding user story or feature, and categorized for further review as documented in https://github.com/SWEN90017-2025-SM1/TDI-court-service-doc-anonymisation/wiki/Issue-Tracking-and-GitHub-Projects#bugs.

A critical part of our E2E testing strategy is ensuring that tests run in an environment that mirrors production as closely as possible. This means configuring our CI/CD pipelines to deploy the application to a staging or test environment where E2E tests can be executed without interference from local development settings. DevOps and QA will collaborate to set up and maintain this environment, ensuring that it has the same configurations, third-party integrations, and security settings as production. This environment will be isolated and reset between test runs to ensure consistency and reproducibility of results.

Furthermore, each E2E test will be meticulously documented. Documentation must include details such as the test scenario, steps taken, expected outcomes, data used for testing, and any assumptions made. This documentation not only aids in troubleshooting when tests fail but also serves as a reference for future test case development and for onboarding new team members. Over time, the E2E test suite should evolve to include both the most common user workflows and edge cases that could impact system reliability. Any flaky tests, which fail intermittently, must be flagged for investigation to ensure that they reflect genuine issues rather than environmental instability.
We cannot yet be more specific about what this may constitute, or what technology will be used to run these tests until we have decided on a tech stack.

## Regression Testing
Upon any changes to existing code, or extensions to features, a test suite comprising of the unit tests of every unit relevant to that feature, in addition to new ones written to accompany the extensions, will be rerun in order to ensure that no breakages have occurred to existing functionality. This extends to unit, integration and e2e tests where relevant.