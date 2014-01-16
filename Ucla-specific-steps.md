### Creating a UCLA SRS site

The following step will create a single SRS site from a random subject area.  The site will contain a single instructor and a single student by default.

```gherkin
Scenario: Log in as an instructor
  Given A ucla srs site exists
  And I log in as an intructor

Scenario: Log in as a student
  Given A ucla srs site exists
  And I log in as a student
```

### Creating a UCLA SRS Crosslisted site

The following step will create a crosslisted site

```gherkin
Scenario: Create a crosslisted site
  Given A ucla crosslisted site exists
  And I log in as an instructor
```
  