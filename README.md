CS-230 Project Reflection

1. Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?

The Gaming Room was a client looking to expand its existing Android game, Draw It or Lose It, into a web-based application that could run across multiple operating platforms. The game allows teams to compete by guessing images as they are gradually revealed during timed rounds. The application needed to support multiple games, teams, and players while ensuring that game and team names remained unique. My responsibility was to design an application that could meet these requirements while addressing performance, security, and compatibility across different operating systems.

2. What did you do particularly well in developing this documentation?

I think I did particularly well at evaluating different operating platforms and explaining why certain options would better support the client's requirements. Rather than automatically choosing one platform, I considered compatibility, security, development resources, and long-term costs. I also made an effort to keep the design practical by distinguishing between features the application needed immediately and improvements that could become useful as the number of users increased.

3. What about the process of working through a design document did you find helpful when developing the code?

The design document helped me organize the application's structure before implementing changes in Java. Creating the UML diagram made it easier to understand the relationships between the Game, Team, Player, and GameService classes. It also helped me see where inheritance, encapsulation, and the Singleton and Iterator design patterns would be useful. Having those relationships established gave me a better understanding of how the classes should interact and made it easier to identify what needed to change as I developed the code.

4. If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revisit the distributed systems portion of the design. Our initial application used the Singleton pattern to manage games through one GameService instance, which worked for the Java prototype. However, this approach would need additional consideration if the application expanded across multiple servers. I would improve the design by explaining how shared game information, unique identifiers, and active sessions would be managed between servers. This would also give me an opportunity to address load balancing and recovery if a server became unavailable.

5. How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

I started by identifying what the client needed the application to accomplish, particularly supporting multiple games, maintaining unique names, and expanding beyond Android. I used those requirements to guide the class structure, select appropriate design patterns, and evaluate operating platforms. I also considered how players would interact with the application, including image loading, game timing, and differences between desktop and mobile devices.

Considering user needs is important because a technically functional application is not necessarily a successful one. If the design does not support how customers intend to use the software, additional features or improvements may provide little value. Understanding those expectations early also helps avoid unnecessary development and costly changes later.

6. How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

My approach was to identify the requirements first, establish the application's basic structure, and then evaluate the technologies needed to support it. I used UML diagrams to visualize class relationships, design patterns to organize functionality, and platform comparisons to understand the advantages and limitations of different operating environments.

In the future, I would continue using this approach while placing more emphasis on identifying the client's priorities early in development. I would distinguish between required functionality and features that could be added later, then develop and test smaller portions of the application before expanding it. I would also consider performance, security, and scalability without assuming that the most complex solution is automatically the best one. The goal would be to develop software that meets the client's needs while remaining practical to maintain and expand.
