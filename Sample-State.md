```
{
  entities: {
  questions: {
    1: {
      id: 1,
      authorId: 3,
      title: "How do I add bullet points in a markdown file?",
      body: "I can't figure out how to add bullet points in my README.md, can anyone help?",
      createdAt: "2022-12-17"
    },
    2: {
      id: 2,
      authorId: 1,
      title: "Matrix transpose in Ruby?",
      body: "I know I'm supposed to do a double-loop over the matrix, but I can't seem to get it to work. Any tips?",
      createdAt: "2022-12-10"
    }
  },
  answers: {
    1: {
      id: 1,
      questionId: 2,
      authorId: 3,
      body: "It's actually impossible to transpose a matrix in Ruby. Have you tried using Python?",
      createdAt: "2022-12-18"
    },
    2: {
      id: 2,
      questionId: 2,
      authorId: 2,
      body: "I'm not sure I understand the question, try asking again later...",
      createdAt: "2022-12-19"
    },
    3: {
      id: 3,
      questionId: 1,
      authorId: 2,
      body: "Use '* '. Make sure to include a space after the star!",
      createdAt: "2022-12-17"
    }
  },
  users: {
    1: {
      id: 1,
      username: "matthewgoodbar",
      email: "matthewgoodbar@heap-overflow.com"
    },
    2: {
      id: 2,
      username: "taylor_m",
      email: "taylor@taylor.com"
    },
    3: {
      id: 3,
      username: "santa1225",
      email: "kris_k@north-pole.org"
    }
  },
  votes: {
    1: {
      id: 1,
      answerId: 1,
      voterId: 1
      voteType: "down"
    },
    2: {
      id: 2,
      answerId: 3,
      voterId: 1
      voteType: "up"
    }
  }
  },
  ui: {
    loading: false
  },
  errors: {
    login: ["Incorrect username or password"],
    textForm: ["Body cannot be blank"]
  },
  session: { currentUserId: 3 }
}
```