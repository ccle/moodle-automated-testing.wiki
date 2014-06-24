# Writing a custom step

Moodle gives us a lot of usable steps out of the box, but you will eventually need to write custom steps.  This can done for a variety of reasons.  In some cases the steps may become too repetitive.  We may want to consolidate a group of steps into a single one.  Or it may be the case that you have a custom plugin that needs additional setup.  In this case you can write a step that does some behind the scenes modification for your plugin.  Or you may want to extend some of the default Moodle steps.  We do this with our data generator since we have special requirements for the courses we build.

So reasons to consolidate are
* Consolidation
* Plugin specific tests
* Extending

## Consolidating tests

A good example for this is adding a file resource to Moodle.  This requires you to 

## Plugin specific

The Public/Private local plugin requires specific tests

## Extending

Building SRS courses using a mixture of our custom data generator and Moodle's Behat data generators.

# Extending behat_base

Extending Behat classes is not done in the usual way you are used to extending a base class.  You generally extend the `behat_base` class to boostrap the Behat environment and generate a subcontext for your class, but you are not allowed to redefine methods or data.

So while we provide a very nifty `behat_ucla` class, you can never really inherit from it.  So how would you override the behavior of the class?  Well, you can't really.  You are allowed to retrieve that class' context.  In this way you can communicate with other Behat classes that define their own steps.  The usual OOP rules apply here, a class' private data will not be accessible. 

Behat gets around inheritance by using Feature Contexts.  In this way, each feature you test is isolated.  If you need to share data between feature contexts, you can always ask Behat for sub contexts -- other classes that extend behat_base.  You can pull as many sub contexts as you need, so in this way you are getting around the limits of single parent inheritance.


