On the book page, users will be able to submit a review and it consists of a rating on a scale of 1 to 5.Users also can write their opinion about a book as a text component to the review. Users will not be able to submit multiple reviews for the same book.

Implementation:

1.Created a page for review where users can rate and write their opinion about the book.
2.Users can review the book by entering username and email-id in the form provided.
3.Since one user cannot give multiple reviews for the same book. We made use of ISBN and Email-id.
4.When a person with the same email-id tries to review the same book then the response will not be accepted into the database.
5.ISBN is acquired from the search page. We stored it in a session and made use of it for further process. 
6.When the user is reviewing a book, he/she can also see the previous comments under  the form given by other users.

Test Cases:

1.When the user with correct credentials submits review then a message “review submitted” will be displayed.
2.And after successful review submission previous comments will be displayed.
3.When the user tries to review the same book multiple times an alert ”Error user had already given rating” will be displayed.