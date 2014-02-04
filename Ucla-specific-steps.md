### Loading a UCLA environment in your feature test

This step will add some extra `$CFG` configs needed for UCLA specific features.  Primarily it will switch you to the UCLA theme, enable public/private and set a current term.

```gherkin
Given I am in a ucla environment
```

### Creating a UCLA site

This step will generate a UCLA site.  You must specify a type.  All sites generated are created with the UCLA format with 10 weeks.

```gherkin
And the following ucla "sites" exists:
  | fullname | shortname | type |
  | course 1 | C1        | srs  |
```

Available types:
* `srs` generates a random SRS site
* collab types
 * `instruction`
 * `instruction_noniei`
 * `non_instruction`
 * `research`
 * `private`
 * `test`


After the creation, you'll be able to reference the site through its `shortname`.  

### Creating users

Creating users is done through Moodle's own steps.  There is no specific UCLA step.

```gherkin
And the following "users" exists:
  | username | firstname | lastname | email            |
  | teacher1 | Teacher   | 1        | teacher1@asd.com |
  | student1 | Student   | 1        | student1@asd.com |
```

### Enrolling users in a UCLA site

This is a meta step that will enroll your users to a UCLA site.  It's almost a clone of Moodle's step:

```gherkin
And the following ucla "enrollments" exists:
  | user     | course | role           |
  | teacher1 | C1     | editingteacher |
  | student1 | C1     | student        |
```

The `course` key is a reference to the site `shortname` you used to create your UCLA site.  This step will eventually include relevant ucla roles.

### Special case UCLA login

This step mirrors Moodle's `And I log in as "user"`, but instead uses the UCLA special case login page.

```gherkin
Given I log in as ucla "teacher1"
```

### Navigating to a UCLA site

This step allows you to browse directly to a site by its given `shortname`

```gherkin
And I browse to site "shortname"
```

### Adding debug a breakpoint

This step will pause your test and wait for console input before continuing. 

```gherkin
Given I put a breakpoint
```

You will see:

```
    And I follow "Modify sections"                                   # behat_general::click_link()
 [Breakpoint] Press [RETURN] to continue...
    And I put a breakpoint                                           # behat_ucla::i_put_a_breakpoint()
```
