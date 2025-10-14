- Data organized / stored in a structured format
- Names, dates, files, pictures, transactions, comments, numbers
- Help make projections, plan for future
- Logical structure
- Database Administrator (DBA) Someone who manages database
## Benefits
- Centralized access
	- Concurrency
	- Multiple can access data at same time
- Security
	- Can require authorization
	- Permissions levels for different users
- Recovery
	- Backup / versioning functionality
- Scalability
	- Up to billions of data points
	- Handles large amounts of data better than spreadsheet
## Database vs Spreadsheet
### Spreadsheet
- CSV (comma-separated value)
- Google Sheets
- Excel
- Flat file systems
- Simpler
- Good for small to medium sized data
- Numbers and words
- Single user / small group
### Database
- Processing speed
- Backup and recovery
- Forced data types
- Concurrent use
- Security
- Scalability
- Relationship focused
## Managing Database
- DBMS - Database Management System
- Interface between raw data and users
- CRUD
	- Create
	- Read
	- Update
	- Delete
- Microsoft Access (Microsoft Office 365)
- MySQL
- Oracle Database
- Microsoft SQL Server
- Can import data into a database, not manual
- Forms
	- Interface for ensure data is entered into db correctly
	- Prevent unaware users from changing settings
## Database Terminology
- Field
	- Single classification of data
	- Columns
- Record
	- Collection of fields relevant to an entity
	- Rows
- Entity
	- Real-world object referenced by record
	- Customer
	- Product
- Attribute
	- Real-world characteristic referenced by field
	- Describe entities
	- Customer name
	- Product price
- Query
	- Request data from database
	- Asking database a question
	- Can add / remove information from database
	- Can update data
- Report
	- Format data from query to understandable / readable format
	- Graphs
	- Charts
## Database Locations
### Offline vs Online
#### Offline
- No internet connection required
- Less risk of cyber attack
#### Online
- Accessible from anywhere
- Offload storage
### Local vs Cloud
#### Local
- Database exists on company owned network
- Could be intranet
- Faster access
- More control
#### Cloud
- Online, hosted by cloud provider
- Internet access required
- Cloud provider manages
- Don't have to worry about scalability
## Levels of Data Structure
### Structured Data
- Clear, separate categories
- Books in library catalog
- Different books, same categories
	- Title, author, publication date
- Stored in tables, relational database
### Semi-structured Data
- Doesn't fit neatly into columns / rows
- Entities share common features
- Types of animals
	- Shared: Scientific name, average size, life expectancy
	- Not shared: Wingspan, beak size, tail length
- Key-Value Store, graph database
### Non-structured Data
- No clear pattern
- Individual facts
- Historical events
- Journals, newspapers, photographs
- Extensible Markup Language (XML)
- Document Database
## Relational Database
- Managed by RDBMS (Relational Database Management System)
- Data organized in tables
- Tables have relationships
- Data is normalized
	- No duplicate records
- Fields and records, columns and rows
- Records must be unique
- Entities can have similar attributes
- Should have Unique Identifier to distinguish records (UID)
- Most common is SQL
- Primary Key
### Schema
- Architecture of database structure
- Defines
	- How data is stored
	- Relationships
	- Access
- Helps different parts of team come to consensus
- Blueprint
#### Conceptual
- High-level ideas
- Maps out database contents
- What data is being used
- Not concerned with how data is processed
- Diagram
- Abstract
- Shows relationship between data
- Doesn't specify what attributes connect them
- Easy to read
#### Logical
- More detailed
- How to structure system
- Shows database type
- Not concerned with technology specifics
	- Language / DBMS
- Technical map of rules and data structures
- Foundation for physical model
- Primary Keys
- Foreign Keys
- Entity names
- Entity relationships
- Attributes
#### Physical
- Most detailed
- Tech stack specifics
	- Language, DBMS
- Technical details
- Performance specifics, hardware required
- Enough information to build database
### Tables
- Records: Rows
- Columns: Fields
- Can get information from other tables
- Relationship
	- Fields across multiple tables that reference same entity
- Constraints
	- Rules on a field
	- NOT NULL - Can't be blank
	- Type / format of data
	- Keeps data consistent
### Keys
- Identify records
#### Primary Keys
- Unique identifier, keeps each record unique
- Single field / column
- Should stay the same for lifetime of record
	- Since used to identify record
- No two records can have same primary key
- Usually numbers
- Can't be blank
#### Foreign Keys
- Reference to same entity in another table
- Primary keys of other / referenced table
- Links information across tables / creates relationships
#### Relationships
- One-to-one
	- Primary key of both tables same
	- Student database, class roster table, club roster table
- One-to many
	- Foreign keys
	- Social media database, users table, posts table
## Non-Relational Database
- NoSQL (Non-SQL, not only SQL)
- Semi-structured, non-structured data
### Key-Value Database
- Keys map to Values
- Keys must be unique
- Usually number / string
- Values can be any data type
- Highly flexible
- Fast
- Simple
- Highly scalable, can grow quickly
- Often used in caches
- Leaderboard
- Online shopping cart
- User profile / App preferences
### Document Database
- Data stored in flexible documents
- Multiple pieces of information per field
- Documents can have layers with complex data types
- Shows data in more natural way
- Increased chance of denormalized data
- Common formats
	- JSON
	- XML
- Blog post
- Social media users
- Computer file system

https://www.youtube.com/watch?v=W2Z7fbCLSTw

[Online SQL Compiler](https://www.programiz.com/sql/online-compiler)
