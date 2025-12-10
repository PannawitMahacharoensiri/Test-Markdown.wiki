## 1. Purpose:
Contain User information, Such as User Role flags, their information and their contact info 

## 2. Primary Key:
**Primary Key : id** (Unique identifier auto generate by Django)

## 3. Superkeys & Candidate Keys:
#### Super Keys:
- {id}
- {email}
- {phone}
- {name, email}__,__  {id, name, is_host} __etc.__

#### Candidate Keys:
- {id}
- {email}
- {phone}

## 4. Foreign Keys:
“No foreign keys.”

## 5. Attributes:
| Attribute  | Type |    Null     |   Description | Example |
| ------------- |:-------------:|:-----------:|:-----------:| :-----------:|
| id     | right foo     |   False          |           |       |
| name      | CharField(255)     |    False         |  <p> Stores either the user's firstname or nickname.<p/>  |       |
| email      | right baz     |   False          |           |       |
| phone      | right baz     |   False          |  <p>Stores the phone number in normalized international (E.164) format. <p/>         |       |
| password_hash    | right baz     |  False           |           |       |
| is_host      | right baz     |   False          |           |       |

## 6. Constraints:
#### Database Contrain: 
- phone number must has length in between 13-16 characters.

#### Business Logic Constraints: 
- phone must be contain in international telephone E.164 phone format.
- User is renter as a default.
- User that not a host can't rent out the land. 

## 7. Functional Dependencies
- **id →** name, email, phone, password_hash, is_host
- **email →** id, name, phone, password_hash, is_host
- **phone →** id, name, email, password_hash, is_host

## 8. Normalization Notes

## 9. Sample Rows
| id  | name |   email     |   phone | password_hash | is_host |
| ----|:-----:|:-----------:|:-----------:| :-----------:|:-----------:|
| 1|Alice|alice@test.com|+66812345678| abcd|True|