In this search feature, if a user has logged in once, the user will be taken to a page where they can search for a book. Users can be able to type in the ISBN number of a book, the title of a book, or the author of a book for searching a book. After performing the search, this website will display a list of possible matching results, or some sort of message if there were no matches. If the user type only part of a title, ISBN, or author name, the search page will find matches for those as well which is called partial search

***

## Implementation
1. We are creating a search bar using form along with a search button.
1. By this search bar user can give input of any key(ISBN,title,author) by which they want to search a book.
1. When user type a text of search key , it will search for books where the books details are equal to given search key
1. After user typed the search key, query, filter, or are used to get the details which are matched to search key
1. Here or is used to search books based on the ISBN or title or author at a time
1. filter is used to filter the given result
1. query is used to return the details of books details which are matched with search key
1. We will be implementing partial search also to make user to search book easily and comfortably
1. For partial searching, like query will be used to get all likely results of the books
1. Then all the books which are matched with search key are displayed and will be given to link to redirect to the book page to know more about a specific details of the book

***

## Test cases
1. Test case: User enters the ISBN number of a book to search in the search bar. Expected Result: Books which are matched with search key i.e., ISBN number will be displayed in a table format.
1. Test case: User enters the title of a book to search in the search bar. Expected Result: Books which are matched with search key i.e., title of book will be displayed in a table format.
1. Test case: User enters an author name to search in the search bar. Expected Result: Books which are matched with search key i.e., author will be displayed in a table format.
1. For user comfort, partial search can also be done.
1. Test case: User enters a part of author name or title of book in case he had forgotten some of the part in the search bar. Expected Result: All Books which are matched with the search key(some part of author or title or ISBN number of a book) will also be displayed.
1. Test case: User enters a invalid ISBN number which is not in the database. Expected Result: An alert with the text "No search found. Please try again" will be displayed.
1. Test case: User enters a invalid title of book which is not in the database. Expected Result: An alert with the text "No search found. Please try again" will be displayed.
1. Test case: User enters a invalid author name which is not in the database. Expected Result: An alert with the text "No search found. Please try again" will be displayed.

