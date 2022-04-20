# Characteristics: 
### Table Name: Users
| Column name | Value Type| Purpose |
| ------------- | ------------- | ------------- |
| User_ID | INT | Primary Key |
| Username | VARCHAR | User chosen name |
| Password | VARCHAR | User chosen password to login |
| Email | VARCHAR | Users chosen email for account recovery |
| School_ID | INT | Foreign key of where the user goes to school |

### Table Name: Profile_History
| Column name | Value Type | Purpose |
| ------------- | ------------- | ------------- |
| User_ID | INT | Foreign Key | 
| Listing_History(Listing_ID) | INT | Foreign Key |
| Message_History(Message_ID) |	INT | Foreign key |

### Table Name: Books
| Column name | Value Type | Purpose |
| ------------- | ------------- | ------------- |
| Book_ID | INT | Primary Key |
| ISBN | VARCHAR | Book identifier |
| Book_Title | VARCHAR | Book title |
| Author_First_Name | VARCHAR |	Books authors first name |
| Autor_Last_Name | VARCHAR | Books authors last name |
| Location | VARCHAR | Which school the book belongs to |

### Table Name: User_Books
| Column name | Value Type | Purpose |
| ------------- | ------------- | ------------- |
| Listing_ID | INT | Primary Key |
| User_ID | INT | Foreign Key |
| Book_ID | INT | Foreign Key |

### Table Name: Schools
| Column name | Value Type | Purpose |
| ------------- | ------------- | ------------- |
| School_ID | INT | Primary Key |
| School_Name | VARCHAR | Name of the school |
| City | VARCHAR | City of the school |
| State | VARCHAR | State of the school |

### Table Name: Messages
| Column name | Value Type | Purpose |
| ------------- | ------------- | ------------- |
| Message_ID | INT | Primary Key |
| Sender_ID(User_ID) | INT | Foreign key |
| Recipient_ID(User_ID) | INT | Foreign key |
| Message_Text | VARCHAR | The message text |

# Sample Values: 
### Table Name: Users
| User_ID | Username | Password| Email| School_ID |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | Steve | 7196759210defdc0 | steve@mail.com | 3 |
| 2 | Jill | 6177398791fgwed9 | jill@mail.com | 2 |
| 3 | Bill | 1497372110aewio3 | bill@mail.com | 1 |

### Table Name: Profile_History
| User_ID | Listing_History | Message_History |
| ------------- | ------------- | ------------- |
| 3 | 2 | 1 |
| 1 | 3 | 2 |
| 2 | 1 | 3 |

### Table Name: Books
| Book_id | ISBN | Book_Title | Author_First_Name | Author_Last_Name | 
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| 1 | 171717 | WW2 facts | Elliot Writer |	
| 2 | 123364 | Biology facts | Sarah Knowledge |	
| 3 | 983460 | Algebra 4 U | Emily Smart |	

### Table Name: User_Books
| Listing_ID |	User_ID | Book_ID |
| ------------- | ------------- | ------------- |
| 1 | 3 | 2 |
| 2 | 1 | 3 |
| 3 | 2 | 1 |

### Table Name: Schools
| School_ID | School_Name | City | State | Address |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | Cascadia | Bothell | WA | 134 AVE NE |
| 2 | UW | Seattle | WA | 14 ST South |
| 3 | WSU | Pullman | WA | 197 CT W |

### Table Name: Messages		
| Message_ID | Message_Text | Recipient	| Sender |
| ------------- | ------------- | ------------- |------------- |
| 1 | “Hello, I would like to meet up for this book.” | 1 | 3 |
| 2 | “What time works for you?” | 3 | 1 |
| 3 | “2 PM works for me!” | 1 | 3 |
