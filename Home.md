# Contracts Example Sample Use Cases

## Create Sample Profiles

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
