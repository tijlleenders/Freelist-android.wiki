# Exceptions
Only used for 'exceptional' situations:
* Bugs
* Violation of public contracts
* NOT FOR FLOW OF CONTROL!
 
Anything that you can reasonably expect to go wrong should not be handled via exceptions.
Instead, use a result object. This does not violating CQS principle (Command Query Separation / Single Responsibility principle) but instead improves upon it.

In short, you should use a result object (not exceptions) if you expect a method:
* to return null results instead of n objects
* to return void (command with side-effects) - but these side-effects could fail


On CQRS vs CQS:
CQRS is not actively pursued. It extends CQRS to the architectural level, having a separate domain model for commands and for queries. Advantages are better scalability (most operations will be reads, better performance and simpler code). Examples are ElasticSearch and database views.