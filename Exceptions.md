# Exceptions
Only used for 'exceptional' situations:
* Bugs
* Violation of public contracts
* NOT FOR FLOW OF CONTROL!
 
Anything that you can reasonably expect to go wrong should not be handled via exceptions.
Instead, use a result object.

This does not violating CQRS (Command Query Responsibility Separation) but instead improves upon it.

In short, you should use a result object (not exceptions) if you expect a method:
* to return null results instead of n objects
* to return void (command with side-effects) - but these side-effects could fail
