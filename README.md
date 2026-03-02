Briefly summarize The Gaming Room client and their software requirements. Who was the client? What type of software did they want you to design?

The Gaming Room is a client that already had a successful Android game called "Draw It or Lose It"—a team-based guessing game where players identify drawings rendered from a stock image library. They approached us to help expand this game beyond Android to reach players on multiple platforms. Their core requirements were to create a web-based version that would work on iOS, Android, Windows, Mac, and Linux devices, support thousands of concurrent players, maintain real-time gameplay during drawing and guessing rounds, and keep user data secure across all platforms.

What did you do particularly well in developing this documentation?

I think the strongest part of this documentation is how it bridges technical decisions with business realities. Instead of just listing platform specifications, I focused on explaining why each recommendation makes sense for The Gaming Room specifically—how Linux saves them money, how the domain model maps directly to their game mechanics, and how security measures protect their players. The documentation doesn't just describe what to build; it tells a story about why this approach sets them up for long-term success. The evaluation table was also effective at presenting complex comparisons in a way that's easy to digest and act upon.

What about the process of working through a design document did you find helpful when developing the code?

Working through the design document first forced me to think through relationships and constraints before writing a single line of code. The domain model exercise was particularly valuable—mapping out how GameService, Game, Team, and Player relate to each other revealed the natural inheritance structure with Entity and highlighted where the Singleton pattern would prevent headaches later. This upfront thinking saves enormous time during coding because you're not constantly refactoring as you discover better approaches. The design document becomes a roadmap that keeps development focused and consistent.

If you could choose one part of your work on these documents to revise, what would you pick? How would you improve it?

I would revise the Evaluation table to include more specific metrics and real-world examples. Right now it describes platform characteristics generally, but it could be stronger with concrete data—like typical cost comparisons for hosting 1,000 concurrent players, specific latency benchmarks for WebSocket connections on different platforms, or examples of companies that successfully scaled similar games on each operating system. Adding this kind of evidence would make the recommendations more persuasive and give The Gaming Room clearer expectations about performance and costs.

How did you interpret the user's needs and implement them into your software design? Why is it so important to consider the user's needs when designing?

I interpreted user needs by starting with the gameplay experience and working backward. Players need the game to feel responsive even on slow connections, so we designed with WebSockets for real-time updates. They want to play with friends regardless of what devices those friends own, so we built around a web-based architecture. They expect their accounts and information to be private, so security is woven throughout every layer. Considering user needs isn't just about features—it's about trust. If players don't enjoy the experience or don't feel safe, they won't come back. The best technical architecture in the world is worthless if it doesn't serve the people actually playing the game.

How did you approach designing software? What techniques or strategies would you use in the future to analyze and design a similar software application?

My approach started with understanding the domain—really grasping how "Draw It or Lose It" works from a player's perspective before thinking about servers or databases. From there, I worked outward: identifying core entities (Game, Team, Player), determining their relationships, and then considering how they'd need to scale. The UML diagram was essential for visualizing these connections before committing to code.

For future projects, I'd add a few more techniques to my toolkit. First, I'd create simple prototypes early to validate assumptions about performance and user experience. Second, I'd map out failure scenarios alongside happy paths—what happens when a player loses connection in the middle of a round? Third, I'd involve operations early in the design process to ensure what we build can actually be deployed and maintained. The goal is always to catch problems when they're still just ideas on paper, not when they're expensive mistakes in production.
