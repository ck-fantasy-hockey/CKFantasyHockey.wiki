# Specifications

### Your database should be pre-populated with sample data. At least three rows per table is expected. The sample data should illustrate a table's functionality, e.g. if the table is part of a many-to-many relationship, the sample data should depict M:M.
```diff 
+ DONE
```

The database is pre-populated with sample data.
    
### Your database should have at least 4 entities and at least 4 relationships, 2  of which must be a many-to-many relationship (only one required).  The entities and relationships should implement the operational requirements of your project, see individual project steps for weekly instruction. 

```diff 
+ DONE
```

The database is composed of Leagues, Users, Teams, Players, TeamsPlayers(M:M) and LeaguesPlayers(M:M). There is a relationship between Teams and Leagues, Teams and Users, Players and TeamsPlayers, and Teams and Leagues. There are more, but this satisfies the minimum of 4 requirement.

### It should be possible to INSERT entries into every table individually.

```diff 
+ DONE
```

**Users** - You can create a new user at the landing page.
**Leagues** - New leagues can be created on the join league page.
**Teams** - New teams can be created after you select a league to join.
**Players** - Players are populated from an external NHL API which was approved by our TA back in Step 0/1.
**TeamsPlayers** - Players and Teams are added to TeamsPlayers upon team creation.
**LeaguesPlayers** - Players and Leagues are added to LeaguesPlayers upon team creation.


### Every table should be used in at least one SELECT query. For the SELECT queries, it is fine to just display the content of the tables, but your website needs to also have the ability to search using text or filter using a dynamically populated list of properties. This search/filter functionality should be present for at least one entity. It is generally not appropriate to have only a single query that joins all tables and displays them.

```diff
! UNSURE
```

Every table is used in at least one SELECT query. The tables are dynamically populated based on the user that is logged in, the teams that they belong to, the leagues that they belong to and the players that are on their teams. Users cannot view each others teams. Additionally, when creating a league, players that are already being used in the league, do not appear in the master roster (when creating a new team). We might need a search mechanism?

### You need to include one DELETE and one UPDATE function in your website, for any one of the entities. In addition, it should be possible to add and remove things from at least one many-to-many relationship and it should be possible to add things to all relationships. This means you need INSERT functionality for all relationships as well as entities. And DELETE for at least one many-to-many relationship.

```diff
+ DONE
```

You can drop (DELETE) players from your team. The players are removed from TeamsPlayers and LeaguesPlayers as a result.

### In a one-to-many relationship (like bsg_people to bsg_planets), you should be able to set the foreign key value to NULL (such as on a person in bsg_people), that removes the relationship. In case none of the one-to-many relationships in your database has partial participation, you would need to change that to make sure they can have NULL values.

```diff
+ DONE
```

You can have a user account without being a member in any leagues or having any teams.

### In a many-to-many relationship, to remove a relationship one would need to delete a row from a table. That would be the case with bsg_people and bsg_certifications. One should be able to add and remove certifications for a person without deleting either bsg_people rows or bsg_certification rows. If you implement DELETE functionality on at least (1) many-to-many relationship table, such that the rows in the relevant entity tables are not impacted, that is sufficient.

```diff
+ DONE
```

When removing a player from a team, the entry is removed from TeamsPlayers and LeaguesPlayers. As a result, neither Teams or Players (or Leagues in the latter case) is disturbed but the association between the two is removed.

# General Rules

### Can be developed using any technology platform which serves content over the web.

Uses React.js and Flask
    
### Should use MySQL/MariaDB as the database back end.

Uses MySQL for a database.

### You should write all the queries and not depend on an ORM or similar mechanism to generate any queries.

Object-Relational Mapping is not used in this project at all.
    
### You can host it anywhere as long as it is accessible to the graders.

Hosted on Heroku and has been accessible to students, TA's and Instructors since day 1.
    
### Apart from Step 0 (see table below), you are required to work on the Project Steps in a Project Group of two students. By the end of Week 1, you are required to submit the names of your team members. It’s recommended that you have a set weekly meeting time to check on the progress and also use tools like version control to keep in sync. You can change groups at most 1 time through the quarter, and then only if you find someone else ready to swap groups.

We have two members in our group and communicate regularly.
    
### Please note that the CS340 database created for you will be deleted from the server at the end of the term.

Not a problem.
