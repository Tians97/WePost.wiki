```
# Sample State

{
  {
    entities: {
      users: {
       1: {
         id: 1,
         username: "Tians",
         authoredStories: [1, 2],
         likedJournals: [3, 4]
       },
       2: {
         id: 2,
         name: "Jeff",
         authoredJournals: [3],
         likedJournals: [1, 4]
       },
       3: {
         id: 3,
         name: "Bo",
         authoredJournals: [4, 5],
         likedJournals: [1, 3]
       },
       4: {
         id: 4,
         name: "jiejie",
         authoredJournals: [6],
         likedJournals: [1, 3]
       }
     },
     stories: {
       1: {
         id: 1,
         author: 1,
         title: "stories 1",
         body: "Stories 1 is about ....",
         category: 1
       },
       2: {
         id: 2,
         author: 1,
         title: "stories 2",
         body: "Stories 2 is about ....",
         category: 2
       }
    },
    comments: {
      1: {
         id: 1,
         authorId: 1,
         storyId: 3,
         body: "nice job"
      }
    },
    likes: {
      1: {
         id: 1,
         storyId: 1,
         userId: 2
      }
    },
    categories:{
      1: {
         id: 1,
         name: "Sport"
      },
      2: {
         id: 2,
         name: "Car"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Invalid username/password"],
    journalForm: ["Journal title cannot be blank"],
  },
  session: { currentUserId: 1 }
}