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
| name      | right bar     |    False         |           |       |
| email      | right baz     |   False          |           |       |
| phone      | right baz     |   False          |           |       |
| password_hash    | right baz     |  False           |           |       |
| is_host      | right baz     |   False          |           |       |

## 6. Constraints:
### <u>Database Contrain</u>

### <u>Business Logic Constraints</u>


## 7. Functional Dependencies
- **id →** name, email, phone, password_hash, is_host
- **email →** id, name, phone, password_hash, is_host
- **phone →** id, name, email, password_hash, is_host

## 8. Normalization Notes

## 9. Sample Rows
