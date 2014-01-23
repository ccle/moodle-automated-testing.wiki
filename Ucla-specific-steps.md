### Loading a UCLA environment in your feature test

This step will add some extra `$CFG` configs needed for UCLA specific features.  Primarily it will switch you to the UCLA theme, enable public/private and set a current term.

```gherkin
Given I am in a ucla environment
```

### Creating a UCLA SRS site

This step will generate a random SRS site with an enrolled student and instructor.

```gherkin
Given A ucla srs site exists
```

Users created:
```
| username | firstname | lastname | email |
| editinginstructor | Editing | Instructor | instructor@asd.com |
| student | Stu | Dent | student1@asd.com |
```

Roles:
```
| user | role |
| admin | admin |
| editinginstructor | editingteacher |
| student | student |
```

### Special case UCLA login

This step mirrors Moodle's `And I log in as "user"`, but instead uses the UCLA special case login page.

```gherkin
Given I log in as ucla "user"
```

#### Default site user logins

To log in as the default users

```gherkin
Given I log in as administrator
Given I log in as instructor
Given I log in as student
```

### Navigating to a UCLA srs site

This step will take you to the generated UCLA SRS site

```gherkin
Given I go to a ucla srs site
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
