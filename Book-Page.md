When user login to this website, he/she will have an option to search a book from the search bar. After clicking on a book from the results of the search page, the user will be redirected to book page, which consists of details about that specific book: its title, author, publication year, ISBN number, and any reviews that users have left for the book in the website.

***

# Implementation
1. Whenever user search for the book, there is an option to view book. Once user click on the view book option, we will show the specific book data in the book page URL.
2. We implemented book method by taking the reference of ISBN.
3. After collecting the user related data in book method, the data is sent to the Book_Page.html by using the jinja2 tag syntax.
4. In Book_Page, we will display the title on the top and then display all the book details in table format.
5. Additionally user will be given an option to reviews or comments about the books.
