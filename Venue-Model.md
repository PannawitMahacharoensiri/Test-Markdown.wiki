## 1. Purpose
Stores a physical place or building information that a host open for rental, A venue can contains one or more bookable spaces.

## 2. Primary Key
__Primary Key : id__ *(Unique identifier auto generate by Django)*

## 3. Superkeys & Candidate Keys
__Super Keys:__<br>
Any attribute set containing at least one candidate key.<br>
Examples:
- {id}
- {id, name}__,__  {id, address, city, province, country} __etc.__

__Candidate Keys:__
- {id}

## 4. Foreign Key
- __owner__ : Unique identification of user who create the Venue.

## 5. Attributes
| Attribute     | Type         |  Null |   Description       | Example |
| ------------- |:------------:|:-----:|:-------------------:| :-----------:|
| id            |  bigint      | No | <p> System-generated primary identifier for the venue record. <p/> |    1   |
| name          | varchar(255) | No | <p> venue display name. <p/> |  Building 10 - Faculty of Engineering Kasetsart University     |
| owner         | ForeignKey   | No | <p> reference to id of the Account who post the Venue <p/>  |   |
| venue_type    | varchar(10)  | No | <p>  Tell how the Venue will be rent out where in Grid(Multiple Spaces) or Whole(only 1 space) <p/> |  |
| address       | varchar(255) | No | <p> <p/> |     |
| city          | varchar(255) | No | <p> <p/> |      |
| province      | varchar(255) | No | <p> <p/> |    |
| country       | varchar(255) | No | <p>  <p/> |        |
| description   | text | Yes | <p> Tell Specific information about the Venue , how it look like where it is <p/> |      |
| is_hide   | boolean | No | <p> if it True Both Host and Renter won't see the venue act as soft-delete <p/> |      |
| created_at    | timestamp  | No | <p> Record creation timestamp. <p/> |  2025-01-10 09:30:12    |
| updated_at    | timestamp  | No | <p> Timestamp of last modification. <p/> |   2025-01-10 10:03:55 |

## 6. Constraints
#### Database Contrain: 
- **UNIQUE :** "None"
- **NOT NULL :** id, name, owner, venue_type, address, city, province, country, description, is_hide, created_at, updated_at
- **Check Constraint :**
    - Every Venue must has owner.
    - The Venue owner is User who create that Venue, and Venue ownership can't be give to other people by User later. 

#### Business Logic Constraints: 
- multiple Venue can has the same {address, city, province, country}, but we treat that situation as outliners so that why we has description field.  
- Users can't manage other user Venue.

## 7. Functional Dependencies
- **id →** name, owner, venue_type, address, city, province, country, is_hide, created_at, updated_at

## 8. Normalization Notes
- Satisfies 1NF: All columns contain atomic value with same type and unique name.
- Satisfies 2NF: The primary key is a single-field attribute(id), so no partial dependencies exist.
- Satisfies 3NF: All non-key attributes depend only on the key and not on other non-key attributes.

## 9. Sample Rows
| id  | name |   owner     |   venue_type | address | city | province | country  | description | created_at | updated_at |
| ----|:-----:|:-----------:|:-----------:| :-----------:|:-----------:|:-----------:|:-----:| :-------:|:-------:|:------:|
| 1|Building 10 - Faculty of Engineering Kasetsart University|5|GRID| 50 Ngamwongwan Road, Lat Yao|Chatuchak| Bangkok | Thailand  | | 2025-11-12 10:11:12 | 2025-11-12 10:11:12 |
