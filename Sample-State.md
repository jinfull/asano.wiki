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
        creator_id: 2,
        assignee_id: 13,
        project_id: 2,
        name: "Onboard EMEA consulting contractors",
        completed: true,
        description: "We need to onboard these contractors ASAP",
        due_date: 2019-06-31
      },
      11: {
        id: 11,
        creator_id: 25,
        assignee_id: 25,
        project_id: 1,
        name: "Investigate Jenkins build failures",
        completed: false,
        description: "Strange build failures on Jenkins, we need to contact our system admin.",
        due_date: 2020-01-15
      },
      12: {
        id: 12,
        creator_id: 14,
        assignee_id: 43,
        project_id: 3,
        name: "Translate app content to Portuguese",
        completed: true,
        description: "We have 20% market share in Portugal, pushing Portuguese localization efforts will have an estimated +30% impact on market share.",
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
