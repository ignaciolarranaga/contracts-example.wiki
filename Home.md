# Contracts Example Sample Use Cases

## 1. Create Sample Profiles

Let's start by creating a few users using the GraphQL API:
```
mutation CreateSampleProfiles {
  client1: createProfile(input: {firstName: "John", lastName: "Doe", profession: "Business Manager", type: CLIENT, id: "john", password: "-TestUser1"}) {
    id, firstName,  lastName, profession, type, balance, amountDue
  }

  client2: createProfile(input: {firstName: "Joe", lastName: "Doe", profession: "Operations Manager", type: CLIENT, id: "joe", password: "-TestUser1"}) {
    id, firstName,  lastName, profession, type, balance, amountDue
  }

  contractor1: createProfile(input: {firstName: "Jane", lastName: "Doe", profession: "Software Engineer", type: CONTRACTOR, id: "jane", password: "-TestUser1"}) {
    id, firstName,  lastName, profession, type, balance, amountDue
  }

  contractor2: createProfile(input: {firstName: "Jess", lastName: "Doe", profession: "Tester", type: CONTRACTOR, id: "jess", password: "-TestUser1"}) {
    id, firstName,  lastName, profession, type, balance, amountDue
  }

  contractor3: createProfile(input: {firstName: "Jennifer", lastName: "Doe", profession: "Project Manager", type: CONTRACTOR, id: "jennifer", password: "-TestUser1"}) {
    id, firstName,  lastName, profession, type, balance, amountDue
  }
}
```

<img width="1726" alt="Sample Profiles Creation" src="https://user-images.githubusercontent.com/15932965/209445353-94848b34-2554-4ba3-901c-b472254431ab.png">

You can also get those profiles with a query like this:
```
query GetProfile {
  getProfile(id: "john") {
    id, firstName, lastName, profession, type, balance, amountDue, maxDeposit, createdBy, createdAt, lastModifiedBy, lastModifiedAt
  }
}
```

## 2. Create Jobs

Let's first login as John and create some jobs from him:

<img width="1727" alt="Login as John" src="https://user-images.githubusercontent.com/15932965/209445874-9ef61eba-ce73-413e-8b13-ca779cd0a7ce.png">

```
mutation CreateSampleJobsForJohn {
  job1: createJob(input: {description: "Develop the PoC", price: 8000}) {
    id, description, clientId, contractorId, contractId, price, paid, paymentDate, createdBy, createdAt, lastModifiedBy, lastModifiedAt
  }

  job2: createJob(input: {description: "Add Integration Tests", price: 2000}) {
    id, description, clientId, contractorId, contractId, price, paid, paymentDate, createdBy, createdAt, lastModifiedBy, lastModifiedAt
  }
}
```

<img width="1725" alt="John Jobs" src="https://user-images.githubusercontent.com/15932965/209445545-a7d2cde6-62d1-426b-a19a-a0e020893d6f.png">

Later same as Joe:
```
mutation CreateSampleJobsForJoe {
  job3: createJob(input: {description: "Manage the Project", price: 5000}) {
    id, description, clientId, contractorId, contractId, price, paid, paymentDate, createdBy, createdAt, lastModifiedBy, lastModifiedAt
  }
}
```
