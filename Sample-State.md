```js

{
  entities: {
    users: {
      11: {
        id: 11,
        teamId: 5,
        username: "jhornacek",
        email: "jeffhornacek@mycorp.com",
        firstName: "Jeff",
        lastName: "Hornacek"
      },
      25: {
        id: 25,
        teamId: 2,
        username: "jstockton",
        email: "johnstockton@mycorp.com",
        firstName: "John",
        lastName: "Stockton"
      }
    },

    projects: {
      1: {
        id: 1,
        ownerId: 11,
        teamId: 4,
        name: "Develop continuous integration tests for mobile apps",
        completed: false,
        description: "As part of the push to full Scrum, we need to be able to have automated CI testing",
        dueDate: 2021-11-01
      },
      2: {
        id: 2,
        ownerId: 6,
        teamId: 7,
        name: "Double marketing initiatives for EMEA region",
        completed: false,
        description: null,
        dueDate: 2020-03-15
      },
      3: {
        id: 3,
        ownerId: 25,
        teamId: 2,
        name: "Reach 50% market cap internationally",
        completed: false,
        description: "We need to increase our market cap by pushing our localization efforts.",
        dueDate: 2019-08-01
      }
    },

    tasks: {
      10: {
        id: 10,
        creatorId: 2,
        assigneeId: 13,
        projectId: 2,
        name: "Onboard EMEA consulting contractors",
        completed: true,
        description: null,
        dueDate: 2019-06-31
      },
      11: {
        id: 11,
        creatorId: 25,
        assigneeId: 25,
        projectId: 1,
        name: "Investigate Jenkins build failures",
        completed: false,
        description: "Strange build failures on Jenkins, we need to contact our system admin.",
        dueDate: 2020-01-15
      },
      12: {
        id: 12,
        creatorId: 14,
        assigneeId: 43,
        projectId: 3,
        name: "Translate app content to Portuguese",
        completed: true,
        description: "We have 20% market share in Portugal, pushing Portuguese localization efforts will have an estimated +30% impact on market share.",
        dueDate: 2019-05-31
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