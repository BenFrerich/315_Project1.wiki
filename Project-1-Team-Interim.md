Welcome to the 315_Project1 wiki!

Group members: Chris Springstead, Brandon Rush, John Grogan, Ben Frerich

Our approach: Our approach to this project was to have an underlying table structure which consisted of an ArrayList of ArrayLists. Get store each of these tables we create a HashMap for our database structure which allows quick look up.

9-20-19: Initial database functions implementation team meeting. At this meeting we discussed the structure that we wanted to pursue for our database. We then settled on the structure mentioned above. We then evenly split the major functions needed like union, insert, project, difference, etc.

9-27-19: With the needed database functions finished. We then contacted Paul on the next steps that we needed to take. He then met with us and helped us implement MyRulesBaseListener for select. With this information we could start testing our grammar with select. After select, we began implementing the other commands needed for the database.

10-2-19: With most of the database functions done, we then focused our attention on our MyRulesBasedListener class. We then had to implement the possible commands. Luckily, with the information obtain from Paul we were able to use the code written for selection for the other possible commands. We were able to take care of most without implementing the same algorithm. One problem we encountered were the fact that some conditional commands could be called from within select and on their own. To handle this we made a few conditional statements to see if the tables where the operations were requested existed both in the temp stack on the DBMS, one on the temp stack, or both normally in the DBMS. Depending on which condition returned turn, we would execute specific instructions.