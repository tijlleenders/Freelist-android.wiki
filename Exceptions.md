# Exceptions
Only used for 'exceptional' situations:
* Bugs
* Violation of public contracts
* NOT FOR FLOW OF CONTROL! Anything that you can expect to go wrong should not be handled via excpetions.

Using a result object is not violating CQRS (Command Query Responsibility Separation) but instead improves upon it.
For example, you should use a result object if you expect a method:
* to return null results instead of n objects
* to return void (command with side-effects) - but these side-effects could fail
