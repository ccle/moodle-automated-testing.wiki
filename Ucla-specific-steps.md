### Loading a UCLA environment in your feature test

This step will add some extra `$CFG` configs needed for UCLA specific features.

```gherkin
Given I am in a ucla environment
```
```php
    /**
     * Loads base configs needed for a UCLA environment.  Primarily,
     * this loads the UCLA theme with public/private and a term.
     * 
     * @Given /^I am in a ucla environment$/
     */
    public function load_default_ucla_environment() {
        global $CFG;
        
        // Set the UCLA theme
        set_config('theme', 'uclashared');
        set_config('enablepublicprivate', 1);
        set_config('currentterm', '14W');
        set_config('forcedefaultmymoodle', 1);
        // Add the gradebook report config
        
        // Some settings need to be active immediately.
        $CFG->enablepublicprivate = 1;
        $CFG->forcedefaultmymoodle = 1;
        $CFG->theme = 'uclashared';
    }
```



### Creating a UCLA SRS site

This step will generate a random SRS site with an enrolled student and instructor.

```gherkin
Given A ucla srs site exists
```
```php
    /**
     * Generates a single random UCLA SRS site.  The site will have two enrolled
     * users, a student and an editing instructor.
     * 
     * @Given /^(A|a) ucla srs site exists$/
     */
    public function ucla_srs_site_exists() {
        // Need the ucla class generator.
        require_once(__DIR__ . '/../generator/lib.php');
        $this->datagenerator = new local_ucla_generator();    
        

        // Create a random UCLA SRS site
        $sites = $this->datagenerator->create_class(array());
        $courseid = array_pop($sites)->courseid;
        $this->course = course_get_format($courseid)->get_course();

        // Call Moodle's own generator to create users and enrollments.
        
        // First create users.
        $data = '| username | firstname | lastname | email |
                | editinginstructor | Editing | Instructor | instructor@asd.com |
                | student | Stu | Dent | student1@asd.com |';
        
        $this->getMainContext()->getSubcontext('behat_data_generators')->
                the_following_exists('users', new TableNode($data));
        
        // Now create enrollments
        $data = "| user | course | role |
                | editinginstructor | {$this->course->shortname} | editingteacher |
                | student | {$this->course->shortname} | student |";
        
        $this->getMainContext()->getSubcontext('behat_data_generators')->
                the_following_exists('course enrolments', new TableNode($data));
        
    }
```
  