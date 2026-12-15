# 🎮 Jigsaw Wizards

<!-- <img src="Images/Logo.jpg" alt="Jigsaw Wizards Logo" width = 250> -->

**Created:** Jan 2026 - Present

**Skills Used:** Creative Thinking, Collaboration, Figma, Narrative Design, Piskel, Trello

**Genre:** Roguelike

**Description:** Jigsaw Wizards is a 2D roguelike where players connect puzzle pieces to form spells used to battle enemy wizards.

**Where to play:** [Most Recent Build - itch.io](https://youbestbelieve.itch.io/jigsaw-wizards-demo)

---

**Problem and Goal**

The problem was figuring out how to make a traditional card game feel new and unique to players. Our goal was to introduce a new way for players to think about and interact with card games.

**Ideation**

As a design and development team, we pitched different ideas to each other about how we could make a card game feel different from traditional card games. We narrowed down our options based on the project's scope, as we originally planned for development to last one semester. 

**Design**

We eventually decided that one way to change traditional card games was to turn the cards into puzzle pieces. Players would have to connect the pieces in specific ways to perform different actions. Afterwards, we decided that the game needed a theme so that we could intentionally design its mechanics around the game world. The idea we landed on was wizards, with each piece having an assigned elemental value (fire, water, earth, or air).

We also established three main pillars for the game: casting cool spells, defeating enemies quickly, and becoming the best wizard. Although we weren't actively working on the narrative from the beginning, we always kept it in the background of our design decisions. We also determined that a roguelike deck builder best fit the vision we were aiming for.

Our rough game loop consisted of the player drawing pieces, placing them in specific configurations, casting spells that deal damage, and then having the enemy attack. This continues until the player either dies or defeats the enemy. If the player wins, they proceed to a shop where they can purchase pieces and upgrades.

Since connecting puzzle pieces was one of our main mechanics, we needed to determine how the system would work. We decided on a 2x2 puzzle layout because it only required one type of piece: a corner piece with an input and output connector. Since each piece also had an assigned element, we came up with possible elemental synergies. For example, fire can connect to fire, air, and earth, while it can only receive connections from fire, air, and water. All four elements have restrictions on what they can connect to and receive connections from. These restrictions allow players to maintain the puzzle-solving aspect of figuring out how to connect their pieces in specific ways.

After establishing the connection rules, we created a list of spells. This list included every possible combination of two to four pieces. We decided that two-piece spells would be weaker than three- and four-piece spells since they are easier to create, with four-piece spells being the strongest.

We also assigned each element a specific stat. Fire represented damage, water represented health, earth represented gold, and air represented probability. These values determined the effects of the pieces within a spell. For example, playing a spell with two fire pieces would only deal damage. However, playing a combination of water, earth, and air could restore health and provide a chance to receive additional gold that turn.

However, players wouldn't be able to immediately connect pieces however they wanted, even if they followed the connection restrictions. We decided to introduce a spellbook that would gradually unlock more spells as players progressed.

Alongside the piece connection and spell mechanics, the shop was another important part of the game. We decided that the shop would sell pieces and piece upgrades using the gold players earned each round. These core mechanics served as the foundation for the game and have changed significantly throughout the production pipeline.

**Implementation and Iteration**

Our development team was able to implement these features in Unity, but before development was complete, we relied on paper prototypes to simulate gameplay and test our mechanics. During these tests, we realized that our original spell system limited the experimentation players could have when creating their decks. Most players gravitated toward building fire-focused decks because fire pieces were the primary source of damage.

We wanted players to have the freedom to win using multiple types of decks. To address this issue, we considered several solutions, including redesigning elemental synergies, changing what spells did, and removing the element-associated stats altogether. After weighing the pros and cons, we decided that all pieces, regardless of their element, would have damage, health, and gold stats, each starting at 1.

We also changed how spells worked by introducing standard and special versions. Standard spells add and multiply stats based on the number of pieces used. For example, a two-piece spell simply adds the base stats together, while a three-piece spell multiplies the total by 2, and a four-piece spell multiplies it by 3. This system removes the bias toward building a predominantly fire-focused deck and gives players more flexibility when creating their builds.

Special spells, on the other hand, each have a unique ability. For example, the spell Fog (water and fire) has a 50% chance of causing the enemy wizard to miss its next attack. The effects become stronger as the number of pieces increases. Other spells can increase stats for the next turn or deal damage through different effects, such as rebound, burn, or poison.

We also wanted spells to have different costs rather than having it depend entirely on what players had in their hands. To accomplish this, we introduced a mana system. The mana cost increases with the number of pieces used, and it also depends on whether the player casts the standard or special version of a spell. Standard spells cost less mana than special spells.

While improving these systems, we realized that some of the spell combinations we had created did not actually follow the connection restrictions we established. We had to decide whether to remove these spells or change the connection rules. Instead, we came up with a third solution: forbidden spells. Forbidden spells override the connection restrictions, allowing their pieces to be placed however the player wants. In exchange, they are among the most powerful spells in the game. Rather than costing mana, forbidden spells require players to sacrifice health to cast them. They can also only be created using four pieces. Their standard versions multiply stats by 4 instead of 3, making them stronger than regular four-piece spells.

We also realized that the shop needed to offer more than just pieces and upgrades. Initially, spells were unlocked automatically after reaching certain level checkpoints. We changed this system so that players would have to purchase spells from the shop instead. Additionally, with the introduction of forbidden spells, we decided to create a separate shop specifically for them.

The normal shop contains pieces, piece upgrades, and regular spells that players can purchase. It also has a limited chance of offering health and mana potions, which restore a portion of the player's health or mana when used. The forbidden shop contains forbidden spells, along with a limited chance of offering permanent health and mana upgrades that increase the player's maximum health and mana capacity.

After designing, developing, and implementing these core systems, we moved on to working on the UI in Figma and developing the narrative. We envisioned two game modes: Story and Endless. In Story Mode, players traverse a tower to defeat an evil wizard who harnesses the power of other wizards. Throughout their journey, they learn more about the magical pieces they possess and the world around them. In Endless Mode, players can continue playing indefinitely and interact with characters they encountered in Story Mode, provided they have discovered everything about those characters during the story.

We also introduced different starting decks in Endless Mode that players could choose from. These features were intended to increase immersion and replayability by giving players more ways to experience the game. Players can also share their deck builds with the game's community and compare how far they have progressed.

By the summer of 2026, we had also brought an art team onto the project. The design team creates character and environment style sheets that the art team uses as references when creating assets. The art team then presents concept art to the design team for approval before fully rendering the assets.

Currently, the design team is focused on polishing the game, while the development team implements the mechanics so that the design team can begin playtesting and addressing balancing issues. This process is still ongoing, and our ultimate goal is to publish the game on Steam.

**Contributions and Reflection**

My main contribution has been serving as one of the lead designers for the project. As a lead designer, I helped organize meetings and ensure that everything we designed was intentional and connected back to our main themes and mechanics.

I've also collaborated on moment-to-moment gameplay, UI mockups, mechanic design, art style sheets, narrative design, and documentation. Our design team worked well together through consistent communication, with each of us contributing to a bit of everything. Overall, the entire team has worked very well together because we share the same goal of creating a polished and finished game.

One of our main challenges has been finding time to work together. During the first semester and summer, we had more opportunities to dedicate time to the project. As our schedules became busier, maintaining that same level of collaboration became more difficult. We also faced challenges finding artists and a composer to join the team. Despite the decrease in production speed, we remain motivated to continue working on the project, which is what we are currently doing.

---

**Project Materials**

- [Images](Images)
- [Documentation]("https://docs.google.com/document/d/1UuXoqZdFFWkQbNKGT5b5B-pSvq87jgyGGa2jwiS1qTA/edit?usp=sharing)

