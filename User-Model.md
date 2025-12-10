## 1. Purpose:
Stores core account information, authentication fields, and role flags used for access control and identification on the platform.

## 2. Primary Key:
__Primary Key : id__ *(Unique identifier auto generate by Django)*

## 3. Superkeys & Candidate Keys:
__Super Keys:__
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
| Attribute  | Type |    Null     |   Description | Example |
| ------------- |:-------------:|:-----------:|:-----------:| :-----------:|
| id     |  bigint    |   False          |    User identifier.       |    1   |
| name      | varchar(255)     |    False         |  <p> Stores either the user's firstname or nickname.<p/>  |  Jim     |
| email      | right baz     |   False          | <p>  User contract email <p/>          |   JimReal@gmail.com    |
| phone      | varchar(25)     |   False          |  <p>User contract phone number.          |       |
| password_hash    | varchar(255)       |  False           |           |  zyxza     |
| is_host      | boolean     |   False          |           |  False     |
| created_at     | timestamp     |   False          |           |      |
| updated_at     | timestamp     |   False          |           |      |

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