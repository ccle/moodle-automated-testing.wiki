#Behat automated testing in Moodle

## Overview

What is Behat?  Behat is BDD.  Test the behavior of a user using human readable tests.  

### Feature files

Behat uses feature files.  You can find these all over moodle.  Find them with grep:

```sh
git grep Feature:
```

They normally exist in the Moodle file structure under a `tests\behat` folder within a Moodle plug-in.  These `*.feature` files are the human readable files that contain tests for behat/selenium to run.   The Feature file has a very simple structure.  Here is a truncated sample from Moodle's `comment.feature` test for the blog plug-in.

```gherkin
@core @core_blog
Feature: Comment on a blog entry
  In order to respond to a blog post
  As a user
  I need to be able to comment on a blog entry

  Background:
    Given the following "users" exists:
      | username | firstname | lastname | email |
      | testuser | Test | User | moodle@moodlemoodle.com |
      | testuser2 | Test2 | User2 | moodle2@moodlemoodle.com |
    And I log in as "testuser"
    ...

  @javascript
  Scenario: Commenting on my own blog entry
    Given I am on homepage
    And I log in as "testuser"
    ...

```

Features are made of up of steps known as [Givens](http://docs.behat.org/guides/1.gherkin.html#givens), [Whens](http://docs.behat.org/guides/1.gherkin.html#whens) and [Thens](http://docs.behat.org/guides/1.gherkin.html#thens).  Behat doesn't necessarily care about how you order these steps (When before a Given before a Then, etc..), but the semantics are there to put you in the BDD mindset.  That is, you should think of these steps as cause and effect mapped to the software concept of input/process/output.  There is a very good [article about BDD](https://sites.google.com/site/unclebobconsultingllc/the-truth-about-bdd) that elaborates more on this.  

In general, you can think of 'Givens' as putting the system in a state, 'Whens' describe a key action and 'Thens' describes the outcome.  You can use [And, But](http://docs.behat.org/guides/1.gherkin.html#and-but) to connect steps and to make your tests read more fluently.

The basic breakdown is now:

```
Feature
   -> Background (optional)
   -> Scenario
      -> Step (Given, When, Then)
```

* [Features](http://docs.behat.org/guides/1.gherkin.html#features) - A single feature can contain multiple scenarios
```gherkin
Feature: title of this test
  A description of what this script will be testing
  This will not be parsed by Behat
```
* [Scenarios](http://docs.behat.org/guides/1.gherkin.html#scenarios) - The core structure for your tests; made up of steps
* [Backgrounds](http://docs.behat.org/guides/1.gherkin.html#backgrounds) - Executes something before a scenario runs. 


```gherkin
Feature: Modify sections
```

### Moodle Integration

Moodle has 

### CCLE Behat Tests

When we create CCLE specific tests, we need to mark them so we can run the in isolation from Moodle's built-in tests.  We will use the `@ccle` tag.  As a way to test for regressions, we will also add a JIRA based tag like so: `@ccle-1234`.  The benefit in this is we can now run the suite of CCLE tests with by adding the `--tags @ccle` parameter.

```sh
vendor/bin/behat --config /path/to/behat/behat.yml --tags @ccle
```

Moreover, when some feature is known to affect another feature, you should run tests on the set of tags affected.  

```sh
vendor/bin/behat --config /path/to/behat/behat.yml --tags @ccle-1234,@ccle-4321
```


#### Workflow

When you create a test, place it under the plug-in or module you are working on.  When something doesn't isn't quite part of a custom plug-in, it will most likely fall under our course `format_ucla` or `local_ucla` plugin.  

