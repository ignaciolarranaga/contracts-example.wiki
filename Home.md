# Contracts Example Sample Use Cases

## Create Users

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
