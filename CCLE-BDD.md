#Behat automated testing in Moodle

## Overview

What is Behat?  Behat is [BDD](http://en.wikipedia.org/wiki/Behavior-driven_development).  Test the behavior of a user using human readable tests.  

## The basic layout

Behat tests live inside the `tests` directory inside moodle plugins.  This is where you will also find unit tests and other relevant testing assets.  Moodle looks for Behat tests in the `test\behat` folder.  So you will usually have:

```
blocks\ucla_course_download\tests\behat
local\ucla\tests\behat
```

And so forth.

### Feature files

Behat tests are written in files with the `feature` extension.  This is where you write the steps that your test will execute..  You can find these all over moodle with grep:

```sh
$ git grep Feature:
admin/tests/behat/display_short_names.feature:Feature: Display extended course names
admin/tests/behat/filter_users.feature:Feature: An administrator can filter user account
admin/tests/behat/upload_users.feature:Feature: Upload users
...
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

### PHP files

Sometimes you will need to write your unique steps for your plugin, this is where you place those files.  The structure of the PHP code is a class that usually extends `behat_base`.  This not classical inheritance, you cannot override the base class methods.  Instead Behat provides you with contexts.  In this way, you can create subcontexts of other Behat classes and use those classes' methods.

### CCLE Behat Tests

When we create CCLE specific tests, we need to mark them so we can run the in isolation from Moodle's built-in tests.  We will use the `@ucla` tag.  The benefit in this is we can now run the suite of CCLE tests with by adding the `--tags @ucla` parameter.

```sh
vendor/bin/behat --config /path/to/behat/behat.yml --tags @ucla
```

Behat provides some advanced functionality if you need to run tag specific tests using Hooks.  This is described in [tagged hooks](http://docs.behat.org/guides/3.hooks.html#tagged-hooks).

#### Workflow

When you create a test, place it under the plug-in or module you are working on.  When you create a test that has no specific plugin associated, it will most likely fall under our course `format_ucla` or `local_ucla` plugin.  

#### Custom steps

When possible, define custom steps so that we start building a CCLE specific library of steps.  An example is soemething like `Given I go to the modify sections tool`.  This step is really a combination of several basic steps like `Given 'user 1' is logged in`, `And I go to course`, `And I turn editing on`, and so forth.  To do something like this, you will need to add a custom Behat definition file.  This is a `php` file that will contain your custom definition.  This is described in detail in [writing step definitions](http://docs.behat.org/quick_intro.html#writing-your-step-definitions).

After adding a new step definition, you will need to run the Moodle `util.php --enable` script so that Behat can generate a new `yml` file.

### Git branches

Create Behat test specific branches using following convention

```sh
test/CCLE-1234-feature-description
```

### Netbeans

Get the Cucumber syntax highlighting plugin.