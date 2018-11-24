Architecture matters.

https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html 
http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod

Top layers depend on lower layers, never the other way around.

"**Conforming to these simple rules is not hard**, and will save you a lot of headaches going forward. By separating the software into layers, and conforming to The Dependency Rule, you will create a system that is intrinsically testable, with all the benefits that implies. When any of the external parts of the system become obsolete, like the database, or the web framework, you can replace those obsolete elements with a minimum of fuss."

###  Activities and Fragments
--------------------------
###   ViewModel per Activity
--------------------------
### Repository with Interface https://martinfowler.com/eaaCatalog/repository.html 
### UseCase class per application use-case to pass data (in one or the other direction)
--------------------------
### Data layer(s) with Interface (EntryDao Interface for Room/SQL Database)
