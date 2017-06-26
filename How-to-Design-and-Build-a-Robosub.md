## Overview:
The following page contains documentation of David Barrett's methods for designing and building a robotic submsersible, as conveyed through a sit-down meeting to a group of research students during the Spring 2017 school year. It also contains links to useful sites, forums, and lesson plans about submersibles.

## Process:
1. **Answer "Why" Question** <br/>
Before starting any project, first answer the question, "why am I designing and building this artifact?" The answer can be as simple as "I want to build a submersible to navigate around a pool" or as complex as "I want a submersible platform with the ability to drop payloads to be used in scientific missions". Without a satisfactory answer to this question, however, there is no point to design.

2. **Determine Necessary Abilities** <br />
Figure out exactly what functions the submersible needs to do; for the prototype robotic submersible, it needs to turn left and right, stop and start, communicate with a camera above the pool, and go to a position. Turning will allow the submersible to steer around the pool, stopping and starting will allow the sub to move when it needs to, but not turn on the moment the program starts. Taking data from a pool camera will allow the sub to know its position and heading, whereupon it can then move to the coordinates, allowing it to effectively navigate.

3. **System Diagram** <br />
The most crucial step is creating a system diagram. Within this diagram, you draw out every part and every component that the submersible needs to perform the abilities determined in the previous step. This includes a wiring diagram showing how components are plugged into one another. These are the parts that you need to either manufacture or buy.

4. **BOM** <br />
In order to begin assembly of the submersible, you first need parts. To get these, put together a Bill Of Materials (BOM) of everything in the system diagram that you need to purchase. The BOM should include the name of the part, a price, a link to the website of purchase (or documentation of a physical location), and a quantity of the part.

5. **Buy and Assemble** <br />
This part is fairly self-explanatory. Buy the parts, put them together. Now, you have a robot body, but without code.

6. **Software Diagram** <br />
Before you begin writing code for the sub, you need to first build a Software Diagram dictating how all of the individual parts fit together. How are the motors controlled? What is the protocol for reading data from the camera? This can be pseudocode, but you need a basic framework that deals with most major use cases to ensure that your code remains legible and usable.
## Resources
- **R/C Sub School**: A curriculum of basic model submersible concepts built by the SubCommittee forum of submersible hobbyists. ([link](http://www.subcommittee.com/sub101.html))