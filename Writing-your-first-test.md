# Walking you through your first test

Writing a Behat test has a cookbook approach.  This will walk you with the assumption that your environment is already working, and you need to add a test to a branch you are working on.  

## Your feature

Let's suppose you need to test that a student can reach their user profile from the control panel.  This tests requires you to log into a course as student, find the control panel, and then find the link to edit the student's user profile.  We'll make an edit, then verify it.  So we can break it down to the following steps:

* log in as a student
* navigate to a course
* find the control panel
* find the link to edit the user profile
* make an edit
* verify

## Creating your files

Since this tests some of the functionality of the Control Panel, we should add our feature file in there.

```
blocks/ucla_control_panel/tests/behat
```

A good name for this feature could be `user_profile.feature`, so let's create the file:

```
blocks/ucla_control_panel/tests/behat/user_profile.feature
```

## Writing your feature

To start, tag your feature file with `@ucla` and `@block_ucla_control_panel`.  We use the `@ucla` for all our tests.  The other tag tells us what plugin you are testing.  Next you'll need to describe your feature.  We use the 'user story' format for this.

### Starting the feature

```gherkin
@ucla @block_ucla_control_panel
Feature: Control Panel user profile
  In order to edit my profile
  As an student
  I need to access the User Profile page through the control panel
```

This bit of code does not get executed.  It's meant to be human readable.  To start the executble 

### Generating data

Remember that each test gets clean slate, so you need to set up the environment for your Feature.  In this case, we need a course and a student enrolled in that course.  This breaks down as:

* course
* student
* student enrolled in that course

Moodle gives us steps to do all this out of the box.  With the following you can generate the user, the course, and the enrollment.

```gherkin
    Given the following "users" exists:
      | username | firstname | lastname | email |
      | student1 | Student | 1 | student@asd.com |
    And the following "courses" exists:
      | fullname | shortname | format |
      | Course 1 | C1 | ucla |
    And the following "course enrolments" exists:
      | user | course | role |
      | student1 | C1 | student |
```

This the minimum amount of setup to get you started with the testing scenario.  

### Acting like a user

To execute the test, you need to pretend you're the user.  As a student, you want to log in, go to the course you're enrolled in, then visit the control panel and click on the 'Edit user profile' link.  As an itemized list this can look like:

* Log in
* Follow course link
* Press control panel button
* Follow the 'Edit user profile' link
* Verify information

```gherkin
Given I log in as "student1"
And I follow "Course 1"
And I press "Control Panel"
When I follow "Edit user profile"
Then I should see 
```

```sh
php admin/tool/behat/cli/util.php --enable
```

First, you checkout your branch.  Since we're working on the assumption that you're adding a new plugin, you'll need to run the upgrade process via the console.  But before you get to that, you'll need to update your git submodules.  

So in order:

1. Checkout your branch
2. Update the git submodules
3. Run the moodle upgrade via console
4. Re-init the Moodle Behat environment

