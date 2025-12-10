## 1. Purpose:
Stores core account information, authentication fields, and role flags used for access control and identification on the platform.

## 2. Primary Key:
__Primary Key : id__ *(Unique identifier auto generate by Django)*

## 3. Superkeys & Candidate Keys:
__Super Keys:__<br>
Any attribute set containing at least one candidate key.<br>
Examples:
- {id}
- {email}
- {phone}
- {name, email}__,__  {id, name, is_host} __etc.__

__Candidate Keys:__
- {id}
- {email}
- {phone}

## 4. Foreign Keys:
“No foreign keys.”

## 5. Attributes:
| Attribute     | Type         |  Null |   Description       | Example |
| ------------- |:------------:|:-----:|:-------------------:| :-----------:|
| id            |  bigint      | False | <p> System-generated primary identifier for the user record. <p/> |    1   |
| name          | varchar(255) | False | <p> User-provided display name (first name or nickname). <p/> |  Jim     |
| email         | right baz    | False | <p> Unique contact email used as an alternate identifier. <p/> |   JimReal@gmail.com    |
| phone         | varchar(25)  | False | <p> Unique phone number stored in normalized E.164 format. <p/> | +39812389678 |
| password_hash | varchar(255) | False | <p> Hash of the user’s authentication password. <p/> |  zyxza     |
| is_host       | boolean      | False | <p> Flag indicating whether the user is permitted to create venues. <p/> |  False     |
| created_at    | timestamp    | False | <p> Record creation timestamp. <p/> |      |
| updated_at    | timestamp    | False | <p> Timestamp of last modification. <p/> |      |

## 6. Constraints:
#### Database Contrain: 
- Unique : email, phone 
- phone number must has length in between 13-16 characters.

#### Business Logic Constraints: 
- phone must be contain in international telephone (E.164) phone format.
- User is renter as a default.
- User that not a host can't rent out the land. 

## 7. Functional Dependencies
- **id →** name, email, phone, password_hash, is_host
- **email →** id, name, phone, password_hash, is_host
- **phone →** id, name, email, password_hash, is_host

## 8. Normalization Notes
- Satisfies 1NF: primary key of User table is "id".

## 9. Sample Rows
| id  | name |   email     |   phone | password_hash | is_host | created_at |updated_at |
| ----|:-----:|:-----------:|:-----------:| :-----------:|:-----------:|:-----------:|:-----------:|
| 1|Alice|alice@test.com|+66812345678| abcd|True| | |