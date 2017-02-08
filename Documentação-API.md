# Índice

* [RF0: User authentication](#rf0-user-authentication)  
* [RF1: Register/View User](#rf1-registerview-user)  
* [RF2: Modify User](#rf2-modify-user)
* [RF3: Register/View Books](#rf3-registerview-books)
* [RF4: Update/read books](#rf4-updateread-books)
* [RF5: Create/read organizations](#rf5-createread-organizations)
* [RF6: Update/read organization](#rf6-updateread-organization)
* [RF7: Verify book’s availability](#rf7-verify-books-availability)
* [RF8: Request a book loan](#rf8-request-a-book-loan)
* [RF9: Respond to a request](#rf9-respond-to-a-request)
* [RF10: Book’s return](#rf10-books-return)
* [RF11: Request change of return date](#rf11-request-change-of-return-date)
* [RF12: Respond to change of return date](#rf12-respond-to-change-of-return-date)
* [RF13: Create user’s feedbacks](#rf13-create-users-feedbacks)
* [RF14: Read/Delete user’s feedbacks](#rf14-readdelete-users-feedbacks)
* [RF15: Create/read user’s wishlist](#rf15-createread-users-wishlist)

# Definições

**ReturnUser**:  
{  
"name": STRING,  
"email": STRING,  
"city": STRING,  
"phone": STRING,  
"avatar": ?,  
"organization": **Organization**  
}

**ModifyUser**:  
{  
"name": STRING, *required*  
"email": STRING, *required*  
"password": STRING, *required*  
"city": STRING,    
"phone": STRING,  
"avatar": ?  
}

**Organization**:  
{  
"name": STRING, *required*  
"description": STRING,  
"email" STRING,
"managers": LIST(**User**) *list of ID’s to receive*  
}

**Book**:  
{  
"title": STRING, *required*  
"subtitle: STRING,  
"isbn10": STRING,  
"isbn13": STRING,  
"avatarBase64": STRING,  
"avatarUrl": STRING,  
"synopsis": STRING,  
"publisher": STRING, *required*  
"publisherDate": STRING,  
"description": STRING,
"authors": LIST(**STRING**),  
"categories": LIST(**STRING**),  
"edition": INTEGER,  
"year": INTEGER,  
"language": STRING,   
"user_id": INTEGER,  
"organization_id": INTEGER,  
}

**Feedback**:  
{  
"transaction_id": INTEGER, *book return transaction id (required)*  
"user": choice {"Owner", "User"}, *user type (required)*  
"user_evaluation": INTEGER, *required*  
"time_evaluation": INTEGER,  
"book_evaluation": INTEGER,  
"interaction_evaluation": INTEGER,  
"comments": STRING  
}

**Wish**:  
{  
"id": INTEGER,  
"isbn10": STRING,  
"isbn13": STRING,  
"title": STRING  
}

# Return Description

All responses *MUST* follow the same pattern:

{  
"message": "Error message", *in case of error*  
"data": {} / []  
}

# PATH Description

### RF0: User authentication

* **PATH**: /api/v1/tokens  
* **GET**:  
**PARAMETERS**:  
{  
"email": STRING,  
"password": STRING  
}  
* **RESPONSES**:
    * **200**: *Authenticated*  
**PARAMETERS**:  
{  
"token": STRING  
}  
    * **401**: *User not authenticated*  
    * **500**: *Unexpected error*

### RF1: Register/View User

* **DESCRIPTION**: Register user, if the registration is complete is scored in gamefication.  
* **PATH**: /api/v1/users  
* **GET**:  
    * **Authetication Required**  
    * **RESPONSES**:
     * **200**: *Returns all users*
     * **401**: *You are not authorized to access this area*
* **POST**:  
**PARAMETERS**:  
{  
"name": STRING,	*required*  
"email": STRING, *required*  
"password": STRING, *required*  
"city": STRING,  
"phone": STRING  
}  
    * **RESPONSES**:  
     * **201**: *User registered successfully*  
     * **409**: *User already exists*  
     * **503**: *Could'nt complete the request*  

**PARAMETERS**:  
{  
ReturnUser  
}  
     * **201**: *User registered successfully*  
     * **409**: *User already exists*  
     * **503**: *Couldn’t complete the request*

### RF2: Modify User

* **DESCRIPTION**: *Modifies any field in a user's registry*  
* **PATH**: /api/v1/users/\<id\>  
* **GET**:  
    * **Authentication Required**  
    * **RESPONSES**:  
     * **200**: *Returns the user with id = \<id\> or null*  
**PARAMETERS**:  
{  
ReturnUser  
}  
     * **404**: *The object you are looking for was not found*
* **PUT**:  
    * **Authentication Required**  
**PARAMETERS**:  
{  
ModifyUser  
}  
    * **RESPONSES**:  
     * **200**: *Modified user*  
**PARAMETERS**:  
{  
ReturnUser  
}  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  
* **DELETE**:  
    * **Authentication Required**
    * **RESPONSES**:  
     * **204**: *User removed*  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*

### RF3: Register/View Books

* **PATH**: /api/v1/books  
* **GET**:  
**PARAMETERS**:  
{  
'title': STRING,  
'subtitle': STRING,  
'isbn10': STRING,  
'isbn13': STRING,  
'authors': LIST(**STRING**),  
'publisher': STRING,  
'publisherDate': STRING,  
'categories': LIST(**STRING**),  
'edition': INTEGER,  
'year': INTEGER,  
'language': STRING,  
'user_id': INTEGER,  
'organization_id': INTEGER,  
'loan': STRING,    **Anything written here will make him search for books that are borrowed**  
}  
    * **RESPONSES**:  
     * **200**: *All the books on the platform were returned or all those that meet the parameters passed to the search*  
**PARAMETERS**:  
{  
Book  
}  
     * **500**: *Unexpected error*  
* **POST**:  
    * **Authentication Required**  
**PARAMETERS**:  
{  
'title': STRING,  
'subtitle': STRING,  
'isbn10': STRING,  
'isbn13': STRING,  
'avatarBase64': STRING,  
'avatarUrl': STRING,  
'synopsis': STRING,  
'publisher': STRING,  
'publisherDate': STRING,  
'description': STRING,  
'authors': LIST(**STRING**),  
'categories': LIST(**STRING**),  
'edition': INTEGER,  
'year': INTEGER,  
'language': STRING,  
'user_id': INTEGER,  
'organization_id': INTEGER,  
}  
    * **RESPONSES**:  
     * **200**: *Book created successfully*  
**PARAMETERS**:  
{  
Book  
}  
     * **300**: *ISBN not found*  
     * **409**: *Book already exists*  
     * **500**: *Unexpected error*

### RF4: Update/read books

* **PATH**: api/v1/books/\<id\>  
* **GET**:  
    * **RESPONSES**:  
     * **200**: *Return the specified book with id = \<id\> or null*  
     * **404**: *The object you are looking for was not found*  
**PARAMETERS**:  
{  
Book  
}  
     * **500**: *Unexpected error*
*  **PUT**:  
    * **Authentication required**  
**PARAMETERS**:  
{  

'title': STRING,  
'subtitle': STRING,  
'isbn10': STRING,  
'isbn13': STRING,  
'avatarBase64': STRING,  
'avatarUrl': STRING,  
'synopsis': STRING,  
'publisher': STRING,  
'publisherDate': STRING,  
'description': STRING,  
'authors': LIST(**STRING**),  
'categories': LIST(**STRING**),  
'edition': INTEGER,  
'year': INTEGER,  
'language': STRING,  
'user_id': INTEGER,  
'organization_id': INTEGER,  
}  
    * **RESPONSES**:  
     * **200**: *Book updated successfully*  
     * **404**: *The object you are looking for was not found*  
**PARAMETERS**:  
{  
Book  
}  
     * **500**: *Unexpected error*  
*  **DELETE**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **204**: *Book deleted*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  

### RF5: Create/read organizations

* **DESCRIPTION**: Organizations register (managers: must be sent between [] example: [1,2,3])  
* **PATH**: /api/v1/organizations  
* **GET**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **200**: *Return all registered organizations*  
**PARAMETERS**:  
{  
Organization  
}  
* **POST**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
"name": STRING, *required*  
"email": STRING, *required*  
"description": STRING,  
"managers": LIST(id’s) *required*  
}  
    * **RESPONSES**:  
     * **201**: *Organization registered successfully*  
**PARAMETERS**:  
{  
Organization  
}

### RF6: Update/read organization

* **DESCRIPTION**: Modifies any information, deletes and views an organization, if managers are modified the new list received will overwrite the previous one  
* **PATH**: api/v1/organizations/\<id\>  
* **GET**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **200**: *Returns the organization with id = \<id\> ou null*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  
**PARAMETERS**:  
{  
Organization  
}  
* **PUT**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
"name": STRING,  
"description": STRING,  
"managers": LIST(INTEGER) *ex.:[1,2,3,4]*  
}  
    * **RESPONSES**:  
     * **200**: *Organization modified successfully*  
**PARAMETERS**:  
{  
Organization  
}  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  
* **DELETE**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **204**: *Organization removed*
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  

### RF7: Verify book’s availability

* **DESCRIPTION**: Return the status (available/unavailable) of the book with the given \<id\>  
* **PATH**: /api/v1/books/availability/\<id\>  
* **GET**:  
    * **RESPONSES**:  
     * **200**: *Return if the book is/isn’t available*  
**PARAMETERS:**  
{  
"status": STRING  
}  
     * **404**: *Book not found*  
     * **500**: *Unexpected error*

### RF8: Request a book loan

* **DESCRIPTION**: Receives a book_id, a user_id and for being a request the loan_status can be omitted being defined by default with 'request'  
* **PATH**: /api/v1/books/borrow  
* **POST**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
"book_id": INTEGER, *required*  
}  
    * **RESPONSES**:  
     * **201**: *Successful registration and send an email to the user of the book*  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error or request already made*

### RF9: Respond to a request

* **DESCRIPTION**: Responds to a request and sends an email to the requestor with the response, the return date does not fall on weekends if it occurs is postponed to the next Monday  
* **PATH**: /api/v1/books/borrow/\<id\>  
* **GET**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **200**: *Returns the request data of id = \<id\>*  
**PARAMETERS**:  
*If it was already accepted*  
{  
"id": INTEGER,  
"loan_date": STRING,  
"return_date": STRING,  
"loan_status": STRING  
}  
*Otherwise*  
{  
"id": INTEGER,  
"loan_status": STRING  
}  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  
* **PUT**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
"status": STRING  
}  
    * **RESPONSES**:  
     * **201**: *Updates the record with the owner's response, updates dates and sends an email to the requesting user*  
     * **404**: *The object you are looking for was not found*  
     * **409**: *Request already answered*  
     * **500**: *Unexpected error*

### RF10: Book’s return

* **PATH**: /api/v1/books/return  
* **POST**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
'loan_id': INTEGER,  
}  
    * **RESPONSES**:  
     * **201**: *Return created*  
     * **400**: *Bad Request*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  
* **GET**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **200**: *Return book’s return information*  
     * **401**: *You are not authorized to access this area*  
**PARAMETERS**:  
{  
"book": **Book**,  
"owner": **User**,  
"borrowed_by": **User**,  
"return_date": DATE,  
"confirmed_by_user": BOOLEAN,  
"confirmed_by_owner": BOOLEAN  
}  
     * **500**: *Unexpected error*

### RF11: Request change of return date

* **PATH**: /api/v1/books/delay  
* **GET**:  
    * **Authentication Required**  
**PARAMETERS**:
{  
"loan_id": INTEGER,
}  
    * **RESPONSES**:  
     * **201**: *Request created*  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  

* **POST**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
"loan_id": INTEGER, *loan’s ID*  
"status": STRING  
}  
    * **RESPONSES**:  
     * **201**: *Request created*  
     * **400**: *Bad Request*  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **409**: *Request already answered*  
     * **500**: *Unexpected error*  

### RF12: Respond to change of return date

* **PATH**: /api/v1/books/delay  
* **POST**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
"loan_id": INTEGER,  
"status": STRING,  
}  
    * **RESPONSES**:  
     * **201**: *Request created*  
     * **400**: *Bad Request*  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **409**: *Request already answered*  
     * **500**: *Unexpected error*  
* **GET**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **201**: *Request created*  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*  
**PARAMETERS**:  
{  
"loan_id": INTEGER,  
"status": STRING  
}

### RF13: Create user’s feedbacks

* **PATH**: /api/v1/feedbacks  
* **POST**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
'transaction_id': INTEGER,  
'user_evaluation': INTEGER,  
'time_evaluation': INTEGER,  
'book_evaluation': INTEGER,  
'interaction_evaluation': INTEGER,  
'comments': STRING  
}  
    * **RESPONSES**:  
     * **200**: *Stores user feedback*  
     * **400**: *Organizations cannot be evaluated*  
     * **401**: *You are not authorized to access this area*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected error*

### RF14: Read/Delete user’s feedbacks

* **PATH**: /api/v1/feedbacks/\<id\>  
* **GET**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **200**: *Return feedback with id = \<id\>*  
     * **404**: *The object you are looking for was not found*  
     * **500**: *Unexpected Error*
* **DELETE**:  
    * **Authentication required**  
    * **RESPONSES**:  
     * **204**: *Delete feedback with id = \<id\>*  
     * **404**: *Feedback not found*  
     * **500**: *Unexpected Error*  

### RF15: Create/read user’s wishlist

* **DESCRIPTION**: Read the user’s wishlist or add a new book into it  
* **PATH**: /api/v1/wish  
* **GET**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
"title": STRING,  
"user_id": INTEGER *required*  
}  
    * **RESPONSES**:  
     * **200**: *Return user’s wishlist*  
     * **404**: *User not found*  
     * **500**: *Unexpected error*  
* **POST**:  
    * **Authentication required**  
**PARAMETERS**:  
{  
"title": STRING, *required*  
"user_id": INTEGER *required*  
}  
    * **RESPONSES**:  
     * **200**: *Book already in the wishlist*  
     * **201**: *Wish added*  
     * **404**: *User not found*  
     * **500**: *Unexpected error*