
# Introduction
Aspire-Mini is a loan application that allows users to apply for loans and do repayments for approved loans. It also supports user/admin login and admin loan approval process

***


# Low Level Design
## Entities and Attributes
1. **User**
   - name
   - email
   - password
   - type(user/admin)
2. **Loan**
   - amount
   - term
   - frequency
   - status
   - paid_amount
3. **Repayment**
   - amount
   - date
   - status
   - paid_amount

## Entity Relations Diagram


![Aspire-Mini-ERD](https://github.com/shivap483/Aspire-Mini/assets/31549297/0febafc7-96ce-48be-b894-b7f0c0e37ffb)

## API design
1. **Health Check:** To see whether the service is up and running.
- endpoint: `GET- /health`
- response: `service working`
2. **Create User:** To create new users in the system
- endpoint: `POST- /v1/user`
- sample body: `{
"name" : "user1",
"email" : "user1@test.com",
"password" : "1234",
"type" : "USER" 
}`
   * name: name of the user (varchar)
   * email: user's email address (varchar)
   * password: user's login password (number)
   * type: user type (enum: `USER`, `ADMIN_USER`)
- response: `User created successfully. userId: 2`

3. **Admin Login:** Endpoint for admin to login
- endpoint: `POST- /v1/admin/login`
- sample body: `{
"email" : "admin1@test.com",
"password" : "1234"
}`
   * email: user's email address (varchar)
   * password: user's login password (number)
- response: `Login successful. Welcome admin!`

4. **Fetch All Loans(Admin):** admin API to fetch all users loans
- endpoint: `GET- /v1/admin/loans`
- response: `[
    {
        "id": 1,
        "paidAmount": 0,
        "frequency": "WEEKLY",
        "loanAmount": 48,
        "repayments": [
            {
                "id": 1,
                "loanId": 1,
                "repaymentAmount": 12,
                "paidAmount": 0,
                "repaymentDate": "2023-06-12T04:59:43.791Z",
                "status": "PENDING"
            },
            {
                "id": 2,
                "loanId": 1,
                "repaymentAmount": 12,
                "paidAmount": 0,
                "repaymentDate": "2023-06-19T04:59:43.791Z",
                "status": "PENDING"
            },
            {
                "id": 3,
                "loanId": 1,
                "repaymentAmount": 12,
                "paidAmount": 0,
                "repaymentDate": "2023-06-26T04:59:43.791Z",
                "status": "PENDING"
            },
            {
                "id": 4,
                "loanId": 1,
                "repaymentAmount": 12,
                "paidAmount": 0,
                "repaymentDate": "2023-07-03T04:59:43.791Z",
                "status": "PENDING"
            }
        ],
        "status": "PENDING",
        "term": 4,
        "userId": 1
    },
    {
        "id": 2,
        "paidAmount": 0,
        "frequency": "WEEKLY",
        "loanAmount": 15,
        "repayments": [
            {
                "id": 5,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-12T05:00:11.607Z",
                "status": "PENDING"
            },
            {
                "id": 6,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-19T05:00:11.607Z",
                "status": "PENDING"
            },
            {
                "id": 7,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-26T05:00:11.607Z",
                "status": "PENDING"
            }
        ],
        "status": "PENDING",
        "term": 3,
        "userId": 2
    }
]`

5. **Approve Loan(Admin):** admin approve user loan
- endpoint: `PUT- /v1/admin/loan/{loan_id}?action=approve`

   * loan_id: id of the loan (varchar)
   * action: admin action (enum: `APPORVE`, `REJECT`)
- response: `{
    "message": "loan approved",
    "updatedLoan": {
        "id": 1,
        "paidAmount": 0,
        "frequency": "WEEKLY",
        "loanAmount": 48,
        "repayments": [
            {
                "id": 1,
                "loanId": 1,
                "repaymentAmount": 12,
                "paidAmount": 0,
                "repaymentDate": "2023-06-12T04:59:43.791Z",
                "status": "PENDING"
            },
            {
                "id": 2,
                "loanId": 1,
                "repaymentAmount": 12,
                "paidAmount": 0,
                "repaymentDate": "2023-06-19T04:59:43.791Z",
                "status": "PENDING"
            },
            {
                "id": 3,
                "loanId": 1,
                "repaymentAmount": 12,
                "paidAmount": 0,
                "repaymentDate": "2023-06-26T04:59:43.791Z",
                "status": "PENDING"
            },
            {
                "id": 4,
                "loanId": 1,
                "repaymentAmount": 12,
                "paidAmount": 0,
                "repaymentDate": "2023-07-03T04:59:43.791Z",
                "status": "PENDING"
            }
        ],
        "status": "APPROVED",
        "term": 4,
        "userId": 1
    }
}`
6. **User Login:** Endpoint for user to login
- endpoint: `POST- /v1/users/login`
- sample body: `{
"email" : "user1@test.com",
"password" : "1234"
}`
   * email: user's email address (varchar)
   * password: user's login password (number)
- response: `Login successful. Welcome user2!`

7. **Create Loan:** user endpoint for creating(applying) for loan
- endpoint: `POST- /v1/loan`

- sample body: `{
    "amount": 12.000,
    "term": 3,
    "frequency": "WEEKLY"
}`

   * amount: loan amount(number)
   * term: loan term(number)
   * frequency: repayment frequency(enum: `WEEKLY`, `MONTHLY`)
- response: `{
    "message": "loan created",
    "loanDetails": {
        "id": 2,
        "paidAmount": 0,
        "frequency": "WEEKLY",
        "loanAmount": 15,
        "repayments": [
            {
                "id": 5,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-12T05:00:11.607Z",
                "status": "PENDING"
            },
            {
                "id": 6,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-19T05:00:11.607Z",
                "status": "PENDING"
            },
            {
                "id": 7,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-26T05:00:11.607Z",
                "status": "PENDING"
            }
        ],
        "status": "PENDING",
        "term": 3,
        "userId": 2
    }
}`
8. **Fetch User Loans:** Endpoint for fetching user's all loans
- endpoint: `GET- /v1/loan`
- response: `[
    {
        "id": 2,
        "paidAmount": 0,
        "frequency": "WEEKLY",
        "loanAmount": 15,
        "repayments": [
            {
                "id": 5,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-12T05:00:11.607Z",
                "status": "PENDING"
            },
            {
                "id": 6,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-19T05:00:11.607Z",
                "status": "PENDING"
            },
            {
                "id": 7,
                "loanId": 2,
                "repaymentAmount": 5,
                "paidAmount": 0,
                "repaymentDate": "2023-06-26T05:00:11.607Z",
                "status": "PENDING"
            }
        ],
        "status": "PENDING",
        "term": 3,
        "userId": 2
    }
]`
9. **Add Repayment:** user endpoint to do loan repayment
- endpoint: `POST- /v1/loan/{loan_id}`
- sample body: `{
    "amount": 2
}`
   * amount: repayment amount(number)
- response : `{
    "message": "repayment successful"
}`




