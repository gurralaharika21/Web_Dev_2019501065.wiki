# Welcome to the Web_Dev_2019501065 wiki!
Feature: Search
**Front End**: The search interface will be visible to the user where he is able to search.
Upon searching he will be taken to book page where he gets the details of searched results.
If no matches found, the user gets a message that there were no matches.

**Server-side**: Upon searching, he will be routed to the search method.
And with the method post, I would get the information about what he has searched.
Then, I will be comparing the following:
Based on the search if it is a digit then I will compare it with the ISBN numbers of my book database.
If it is a character then I would compare it with the titles of the books from my database.
But, if both of those do not work I would compare with the author's name.
The result of searching would be passed to the search template as the response.
The database model here is BOOK, the attributes are it's ISBN number which is unique.
Title of the book
Author of the book
Year of publication.




