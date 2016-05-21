# Team Robo-Patrol

| Name | Function | Responsibilities |
| --- | --- | --- |
| Simon Schwarz | Product Owner ||
| Lucas Neiva | Scrum Master | Docker ||
| Marco Strobel | CTO | TurtleBot Nodes |
| Dave Kramer | System Engineer ||
| Stefanie Wehrle | Member | YouTrack |
| Rémi Georgiou | Member | Unit Testing |
| Joel Simmler | Member ||
| Jonathan Werren | Member ||
| André Stocker | Member ||

## Organisation and Tools

### Code & CI Tools

* Code: [Github](https://github.com/robopatrol)
* Developer Documentation: Committed Markdown files, versioned inside the respective code repository.
* Testing / Continuous Integration: [Travis CI](https://travis-ci.org/DeeVeX/Robo-Patrol)
* Deployment: [Docker](https://hub.docker.com/u/robopatrol/)

### Planning Tools

* Issues & Scrum Board: [YouTrack](https://robopatrol.myjetbrains.com/)
* Documentation: Github Wiki. For more complex documents, we use Google Docs and export the results to Github.
* Communication: The team uses a group chat (Telegram). Github commits are automatically pushed to the chat.
* Meetings: At least one weekly scrum on Mondays. Retro/Planning between sprints.
* For planing poker and retro sessions, we use a simple web-based tool called [Pointing Poker](https://www.pointingpoker.com).

### YouTrack

YouTrack by JetBrains is used for issue tracking and Scrum support. Link: https://robopatrol.myjetbrains.com/

To login, please click the Github icon on the bottom of the login screen to use your Github credentials.

**Tip:** Create Dashboard widget with your assigned issues, or issues where you're helping: 
On the dashboard, add a 'Issues' widget, as search query use: `#{Assigned to me} or Helper: me`

#### How to reference issues in git commit messages

`[some comment text] #issueID <command_1> [command_2] ... [command_n]`