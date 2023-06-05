
# Introduction
Aspire-Mini is a loan application that allows users to apply for loans and do repayments for approved loans. It also supports user/admin login and admin loan approval process

***


# LLD
## Entities and Attributes
1. User
   - name
   - email
   - password
   - type(user/admin)
2. Loan
   - amount
   - term
   - frequency
   - status
   - paid_amount
3. Repayment
   - amount
   - date
   - status
   - paid_amount

## Entity Relations Diagram


![Aspire-Mini-ERD](https://github.com/shivap483/Aspire-Mini/assets/31549297/0febafc7-96ce-48be-b894-b7f0c0e37ffb)

## APIs
1. Create User:
- endpoint: `POST- /v1/user`

