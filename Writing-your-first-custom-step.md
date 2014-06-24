# Writing a custom step

Moodle gives us a lot of usable steps out of the box, but you will eventually need to write custom steps.  This can done for a variety of reasons.  In some cases the steps may become too repetitive.  We may want to consolidate a group of steps into a single one.  Or it may be the case that you have a custom plugin that needs additional setup.  In this case you can write a step that does some behind the scenes modification for your plugin.  Or you may want to extend some of the default Moodle steps.  We do this with our data generator since we have special requirements for the courses we build.

So reasons to consolidate are
* Consolidation
* Plugin specific tests
* Extending

### Consolidating tests

A good example for this is adding a file resource to Moodle.  This requires you to 

### Plugin specific

The Public/Private local plugin requires specific tests

### Extending

Building SRS courses using a mixture of our custom data generator and Moodle's Behat data generators.

# Adding your file

Your custom Behat need to be added in a PHP file that extends the `behat_base` class.  These file name is prefixed with `behat_` and needs to be in the `tests\behat` folder.  They don't necessarily need to be in the same folder as the feature file that will use the steps, but in most cases they will be.  This file will not be visible to Moodle's `behat.yml` until you run the init script.

## Boilerplate

Depending on where your test will live, the boilerplate usually goes like

```php
<?php

require_once(__DIR__ . '/../../../../lib/behat/behat_base.php');

use Behat\Behat\Context\Step\Given as Given,
    Behat\Gherkin\Node\TableNode as TableNode,
    Behat\Mink\Exception\ExpectationException as ExpectationException,
    Behat\Mink\Exception\DriverException as DriverException,
    Behat\Mink\Exception\ElementNotFoundException as ElementNotFoundException;

class behat_my_custom_steps extends behat_base {
   // Class definition
}

```

## Extending behat_base

Extending Behat classes is not done in the usual way you are used to extending a base class.  You generally extend the `behat_base` class to boostrap the Behat environment and generate a subcontext for your class, but you are not allowed to redefine methods or data from `behat_base`, or any other class that extends `behat_base`.

So while we provide a very nifty `behat_ucla` class, you can never really inherit from it.  So how would you override the behavior of the class?  Well, you can't really.  You are allowed to retrieve that class' context.  In this way you can communicate with other Behat classes that define their own steps.  The usual OOP rules apply here, you can access protected or public methods and data.  The `behat_base` class includes some very useful methods to find elements on a page that you will use frequently.

### Behat inheritance

Behat gets around inheritance by using Feature Contexts.  In this way, each feature you test is isolated.  If you need to share data between feature contexts, you can always ask Behat for sub contexts -- other classes that extend behat_base.  You can pull as many sub contexts as you need, so in this way you are getting around the limits of single parent inheritance.

But this also means that you cannot override other classes.  When you do this, Behat will complain that you are creating duplicate steps.  Behat does not search for classes and methods, it searches for step definitions defined as Regex patterns.  The good news is that you don't need to know how to manipulate Regex, Behat will generate steps for you.

## Generating Behat steps

When Behat finds a step in your `feature` file that it does not recognize, it will mark the test as failed, continue until all tests are complete and finally print out the missing step complete with PHP method definition.  

```sh
3 scenarios (2 passed, 1 undefined)
39 steps (29 passed, 9 skipped, 1 undefined)
0m29.91s

You can implement step definitions for undefined steps with these snippets:

    /**
     * @Given /^I have a custom step with "([^"]*)" and "([^"]*)"$/
     */
    public function iHaveACustomStepWithAnd($arg1, $arg2)
    {
        throw new PendingException();
    }
```

Here Behat skipped some steps after finding an undefined step and suggests how you can define it.  You can then copy/paste this code into your custom class

```php
<?php

require_once(__DIR__ . '/../../../../lib/behat/behat_base.php');

use Behat\Behat\Context\Step\Given as Given,
    Behat\Gherkin\Node\TableNode as TableNode,
    Behat\Mink\Exception\ExpectationException as ExpectationException,
    Behat\Mink\Exception\DriverException as DriverException,
    Behat\Mink\Exception\ElementNotFoundException as ElementNotFoundException;

class behat_my_custom_steps extends behat_base {
    /**
     * @Given /^I have a custom step with "([^"]*)" and "([^"]*)"$/
     */
    public function iHaveACustomStepWithAnd($arg1, $arg2)
    {
        throw new PendingException();
    }
}

```

At this point, you can rename your method from `iHaveACustomStepWithAnd($arg1, $arg2)` to `i_have_a_custom_step($string, $int)`, and Behat won't care so long as the Regex pattern `@Given /^I have a custom step with "([^"]*)" and "([^"]*)"$/` remains the same.  You will usually have to rename your method to keep Moodle coding standards.

