# Best Practices: Unit Tests
Below I will try to give a general understanding of best practices which we expect for writing of unit tests in Zowe Explorer. We will start from the set of rules and antipatterns going to an example of a “bad” unit test and how it should be fixed. Just for your reference we use Jest for Unit Testing of project, if you want to dive deeper (and it’s recommended) documentation is here: https://jestjs.io/en/

## Best practices
Here I will try to briefly describe what you should take into account writing unit tests of any complexity.

### Unit Test should be trustworthy
It’s kinda Captain Obvious style, but unit tests should fail when something goes wrong. It may sound as a simplest thing in universe, because that’s what tests are existing for, but it’s not impossible scenario to write something like that:
```javascript
function increment(number) {
    // Let's imagine this condition below is failed scenario
    if (number === 7) {
        return 123;
    }

    number++;
    return number;
}

describe("Test Something", () => {
    it("Test increment", () => {
        const res = doSomething(7);
        expect(typeof res).toBe('number');
    });
});
```
Here you can see a definitely failed scenario, where the function works incorrectly (_number equals to 7_), but our Unit Test will never fail because of that, it will simply pass. So to summarise: be sure that you actually test something in the end.

### One Unit Test - one use case
Another thing which may be obvious, but many people forget about it: one test should verify one specific thing. If you ignore this rule and test **many** things in **one** Test Case then your code will become unreadable very quickly and even worse: it will be failing from any minor change in merged logic, and it will be very hard to figure out why, so tests won’t tell where the problem sits exactly. Let’s see again:
```javascript
function increment(number) {
    if (number === 7) {
        return 123;
    }

    number++;
    return number;
}

describe("Test Something", () => {
    it("Test increment", () => {
        const res1 = doSomething(1);
        expect(typeof res1).toBe('number');
        expect(res1).toBe(2);

        const res2 = doSomething(7);
        expect(typeof res2).toBe('number');
        expect(res2).toBe(123);

        const res3 = doSomething('2');
        expect(typeof res3).toBe('number');
        expect(res3).toBe(3);
    });
});
```
Here you can clearly see **3 test cases** to be covered inside of **1 unit test**:
1. Common case of execution;
2. Outstanding case of execution;
3. Execution with string parameter;

So what we would like to see is:
**Describe** => 3 x **it**

Just to be very specific - I’m not saying you can’t call a testable function more than 1 time - you can, but you should have a very specific reason for that. If you want an example: **authorisation should be done incorrectly 3 times in the row to give a user a cooldown, during which all further requests will be locked**. Here you will need to call the same function more than 1 time to generate this behavior, but as I said it's a very specific case.

The right way will be:
```javascript
function increment(number) {
    if (number === 7) {
        return 123;
    }

    number++;
    return number;
}

describe("Test Something", () => {
    it("Test Common execution", () => {
        const res = doSomething(1);
        expect(typeof res).toBe('number');
        expect(res).toBe(2);
    });
    it("Test Outstanding execution", () => {
        const res = doSomething(7);
        expect(typeof res).toBe('number');
        expect(res).toBe(123);
    });
    it("Test String parameter execution", () => {
        const res = doSomething('2');
        expect(typeof res).toBe('number');
        expect(res).toBe(3);
    });
});
```

### Unit Test should be isolated
Shortly speaking - your unit tests shouldn’t share dependencies, otherwise they will run incorrectly. Exact rules for you can sound like:
1. **Never** share state between different test cases (**it** blocks);
2. If you _mock/spy_ on function be sure that you reset mocks before other test case runs;

If you still need to share some mocks of data structures/function implementations between test cases be sure that you move them outside of the exact test case (to **describe** block level at the very least, or preferably to `_mocks_` folder and logically named file.

If your tests are isolated properly you can use simple _[resetAllMocks](https://jestjs.io/docs/en/jest-object#jestresetallmocks)_ in _[beforeEach/afterEach](https://jestjs.io/docs/en/api)_ to be sure that your mocks are reset.

### Unit Test should have clear purpose
When you just implement the new functionality or try to cover the old one be sure that you test real things: no need to invent impossible cases just to cover it with tests. Here below you can see a test which verifies incorrect behavior in the case which the target function wasn’t implemented for: increment function should increment **numbers** but for some reason we check it specifically for object.
```javascript
function increment(number) {
    if (number === 7) {
        return 123;
    }

    number++;
    return number;
}

describe("Test Something", () => {
    it("Test increment with object", () => {
        const res = doSomething({});
        expect(isNaN(res)).toBe(true);
    });
});
```
Another problem might be is you’re testing a thing which has no logical value, like:
```javascript
expect(registerCommand.mock.calls.length).toBe(68);
```
Number of calls for specific functions has no value or meaning, it’s just a number, so avoid such checks.

## Practical advices
Here I would like to give you some tips about exact implementation of specific checks/structures/mocks.

### Verifying functions
Don’t verify **number** of calls, but how exactly the target function was called, I’ve shown bad example above, but generally speaking you would like to segregate possible scenarios on:
1. **Function wasn’t executed** - here you don’t care about arguments, because execution didn’t happen, and right way will be to verify it using [toHaveBeenCalled](https://jestjs.io/docs/en/expect#tohavebeencalled);
2. **Function was executed** - here you should care about arguments/results more than about calls, because numbers give you no picture of how the function was executed exactly. For better checking verify arguments which were [passed to function](https://jestjs.io/docs/en/expect#tohavebeencalled)(`expect(executeCommand.mock.calls.map((call) => call[0])).toEqual(["workbench.action.nextEditor", "workbench.action.nextEditor", "workbench.action.nextEditor"]);`) or [check results](https://jestjs.io/docs/en/mock-function-api.html#mockfnmockresults) of the call, if you don’t have direct access to it in test;

### Know your mocks
When you want to mock data/function check under which category of usage it falls and use it accordingly:
1. **Mock specific for test case** (e.g. you want to test specific API error handling and mock error object for this purpose) - keep it inside of test case (**it** block), but be sure you use proper variable name and comments;
2. **Mock specific for group of test cases** (e.g. you verify how specific function runs in different use cases, you mock function which is called inside of this logic in more than one test case, it can be some util for example) - move it to the level of group (**describe** block) and be sure that you reset it between test case runs;
3. **Mock use between different groups/files** (e.g. you have a mock for API provider which is used application-wise) - move it to `_mocks_` folder and place in logically fitting file, and, of course, be sure that you reset it between usages;

### Mocking functions
There’s a principal question in the topic which sounds like: do I need to override the function?
* If **yes**, it means you would like to intentionally cut off existing implementation for function (good reason is to prevent attempts to connect to the server), also you might not care about logic inside function at all you just want to [mock return value](https://jestjs.io/docs/en/mock-functions#mock-return-values);
* If **no**, it means accordingly that you need to keep existing implementation of function because what it does is valuable for testable unit (e.g. you try to verify calls to some util which formats data and those results are used later);

In the first case you would like to use [jest.fn()](https://jestjs.io/docs/en/mock-function-api) in the second [jest.spyOn](https://jestjs.io/docs/en/jest-object#jestspyonobject-methodname). Also the good point for usage of **spyOn** may be [mockRestore](https://jestjs.io/docs/en/mock-function-api#mockfnmockrestore) which will allow to mock one call in sequence, but restore original implementation for others. Also keep in mind that recommended way of mocking functions is to **keep mocks on the level module** where they’re used, e.g.:
```javascript
const fs = require('fs');

Object.defineProperty(fs, "writeSync", {get: jest.fn()});
fs.writeSync.mockReturnValue(true);
```
So when you reset/mock return/etc. it will be visible where exactly you do it.

If you’re not sure - feel free to contact the community and ask about your tests!
