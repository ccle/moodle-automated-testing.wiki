#Behat automated testing in Moodle

## Overview

What is Behat?  Behat is [BDD](http://en.wikipedia.org/wiki/Behavior-driven_development).  Test the behavior of a user using human readable tests.  

### Feature files

Behat uses feature files.  You can find these all over moodle.  Find them with grep:

```sh
git grep Feature:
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

### Moodle Integration

Moodle has a very integrated Behat experience.  Once you have your environment set up, you can initiate the Behat environment in Moodle with some commands.

```sh
php admin/tool/behat/cli/init.php
```
You use the `init.php` script the first time you're going to set up the Behat environment, or after you've upgraded your Moodle environment.  It's important to keep this in mind since it's very likely you'll be upgrading versions in your code as well as taking in patches that change Moodle plug-in versions.  Moodle usually detects this and asks you to run the `init.php` script.

```sh
php admin/tool/behat/cli/util.php --enable
```

This will 'enable' the Behat environment in Moodle.  It will put Moodle in a test mode.  Note that this is a full switch in the Moodle database.  Your previous user accounts and pre-built courses will be gone.  Also note that this is what generates the Behat YAML file.  This means that if you add new features or step definitions, you will need to run this script again so that Moodle is aware of it.

```sh
php admin/tool/behat/cli/util.php --disable
```

This will disable the Behat test environment.

### CCLE Behat Tests

When we create CCLE specific tests, we need to mark them so we can run the in isolation from Moodle's built-in tests.  We will use the `@ucla` tag.  As a way to test for regressions, we will also add a JIRA based tag like so: `@ccle-1234`.  The benefit in this is we can now run the suite of CCLE tests with by adding the `--tags @ucla` parameter.

```sh
vendor/bin/behat --config /path/to/behat/behat.yml --tags @ucla
```

Moreover, when some feature is known to affect another feature, you should run tests on the set of tags affected.  

```sh
vendor/bin/behat --config /path/to/behat/behat.yml --tags @ccle-1234,@ccle-4321
```

Behat provides some advanced functionality if you need to run tag specific tests using Hooks.  This is described in [tagged hooks](http://docs.behat.org/guides/3.hooks.html#tagged-hooks).

#### Workflow

When you create a test, place it under the plug-in or module you are working on.  When you create a test that has no specific plugin associated, it will most likely fall under our course `format_ucla` or `local_ucla` plugin.  

#### Custom steps

When possible, define custom steps so that we start building a CCLE specific library of steps.  An example is soemething like `Given I go to the modify sections tool`.  This step is really a combination of several basic steps like `Given 'user 1' is logged in`, `And I go to course`, `And I turn editing on`, and so forth.  To do something like this, you will need to add a custom Behat definition file.  This is a `php` file that will contain your custom definition.  This is described in detail in [writing step definitions](http://docs.behat.org/quick_intro.html#writing-your-step-definitions).

After adding a step definition, you will need to run the Moodle `util.php --enable` script so that Behat can generate a new `yml` file.

### Git branches

Create Behat specific branches for new feature tests.  Use the following convention

```sh
behat\CCLE-1234-feature-description
```

### Netbeans

Get the Cucumber syntax highlighting plugin.  