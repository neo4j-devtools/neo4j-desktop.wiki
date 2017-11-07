Neo4j Desktop FAQ
Neo4j Desktop is a consumer-level application for working with Neo4j.

What is Neo4j Desktop?
Neo4j Desktop is a "normal" double-clickable application that makes it easy for anyone to run a local Neo4j installation.
How is it different than the current "Neo4j Desktop"?
Well, the current Desktop is a repackaged Neo4j Server that runs as an application. This incarnation is instead more of an installer, it fetches an appropriate JVM and also downloads a Neo4j version of your choice.
What does Neo4j Desktop install?
An electron-shell based native application
A JVM to run Neo4j. Currently we're using a Zulu JVM.
Neo4j Enterprise Developer Edition
Graph Apps built on Neo4j
Neo4j Enterprise? How is license compliance managed?
We'll only allow registered users to download and manage a local Neo4j Enterprise. 
Registration will occur through Auth0 (the same identity/authorization provider used by Sandbox and Neo4j Browser). The registration will require an activation email to ensure that we have a valid email address.
Commercial customers can request an activation key to register the software.
What platforms are supported?
Neo4j Desktop is available for Windows, MacOS and Linux (limited set of distributions)
Where should users report errors/issues?
Right now, we'd prefer to direct any github-level issue reporting to the Neo4j/Neo4j github repository itself. We don't want to create any new channels for this.
That said, we do anticipate/plan to eventually integrate the same Intercom service used by Neo4j Browser, allowing an in-application communication channel. That's convenient for chats, but not ideal for issue reporting and tracking. 
For customers, Zendesk is still the go-to place. 
What will the Neo4j Desktop be able to do in the future? 
Download and install other locally hosted products.  
Direct installation of clusters ? 
