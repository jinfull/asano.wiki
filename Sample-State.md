```js

{
  entities: {
    projects: {
      1: {
        id: 1,
        name: "Develop continuous integration tests for mobile apps",
        owner_id: 11,
        team_id: 4
      },
      2: {
        id: 2,
        name: "Double marketing initiatives for EMEA region",
        owner_id: 6,
        team_id: 7
      },
      3: {
        id: 3,
        name: "Reach 50% market cap internationally through product localization efforts",
        owner_id: 25,
        team_id: 2
      }
    },

    users: {
      11: {
        id: 11,
        first_name: "Jeff"
        email: "jeffhornacek@mycorp.com"
      },
      25: {
        id: 25,
        first_name: "John"
        email: "johnstockton@mycorp.com"
      }
    },

    tasks: {
      10: {
        id: 10,
        project_id: 1,
        assignee_id: 13,
        due_date: 2019-06-31
      },
      11: {
        id: 11,
        project_id: 1,
        assignee_id: 25,
        due_date: 2020-01-15
      },
      12: {
        id: 12,
        project_id: 3,
        assignee_id: 43,
        due_date: 2019-05-31
      }
    }

  },

  ui: {
    loading: true/false
  },

  errors: {
    session: ["Incorrect username/password combination"],
    project: ["Project name cannot be blank"],
  },

  session: { currentUserId: 25 }
}
