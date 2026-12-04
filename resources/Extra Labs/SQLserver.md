# Lab: Sql Server

# Objective:
Learn how to navigate a sql  server and some basic commands. This is a local server run on a linux machine but most server’s will be run in a cloud environment. Download the VM here and import it into your virtual box:
- https://drive.google.com/file/d/1g5xg0mtKQo_BARnD7YZSYhforfk7J04F/view?usp=drive_link
- Please add screenshots for 8 of the task to show your work.
- Add a comment to each line what the command does



# Task:
- Run the command sudo mysql in the terminal password is solarwinds123
- Run the command use nfl_players;
- Run the command show tables;
- Run the command Select * from nfl_qb;
- Run a command to only select name from nfl_rb;  Name is coming from the column in the table.
- Run a command to select all quarterbacks with a specific number
- Select * from nfl_qb where number = ‘’;
- Run a command to sort nfl_rb by number use the order by command
- Run a command to select nfl_rb where number is > 8
- Run a command to update the super_bowl table to fix the 1997 superbowl
- Update super_bowl set winning_team = ‘teamname’ where superbowl_number = 1997;
- Run a command to select the number of mvp each player one
- Use to need the count tool
- Can you order by which has the most mvps?
- Create a new table in sql
- CREATE TABLE table_name (
	- column1 datatype,
	- column2 datatype,
	- column3 datatype,
   ....
	- );
- Populate the table
- - Insert into table (column1, column2, column3);
- Run a command using the like clause for sql
- - Where team like ‘%Text%’
- Run a command to get the average jersey number of a nfl qb
- Can you create a join statement to join two tables together on select parameters?  Join the superbowl table on the qb table and see what active qb have an mvp?  This command is hard and not easy try and figure out on your own and i will help if you feel you get stuck.
- Run a command to get the average jersey number from nfl rb’s
- Run a command to get the sum of jersey number from nfl qb’s
- Run a command that uses the between functionality
- Delete a record from one of the tables
 - Use the AS functionality to change a column name in your output


