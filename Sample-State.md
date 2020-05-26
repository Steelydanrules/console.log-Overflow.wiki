The below page is a conglomeration of the index page (with questions listed) and the question_url page

{
  entities: {
    questions: {
      1: {
        id: 1,
        title: "I can't log to the console in ruby"
        body: "I've been up all night and I can't get this to work!",
        asker_id: 10,
        likerIds: [20,30],
      },
      2: {
        id: 2,
        title: "Why won't my code work?"
        body: "Look at the below: <pretend you see some broken code here>",
        asker_id: 20,
        likerIds: [10,30],
      }
    },
    users: {
      10: {
        id: 10,
        email: "aaaaa@yah00.com",
        display_name: "steelydanrules",
        asked_questions: [1],
        liked_questions: [10],       
      },
      20: {
        id: 20,
        email: "Omelnykov21@gmaillil.com",
        display_name: "shakhtarnumber1fan",
        asked_questions: [2],
        liked_questions: [1],       
      },
      30: {
        id: 30,
        email: "yoko_ono@hothothotmail.com",
        display_name: "john_lennon",
        asked_questions: [],
        liked_questions: [1, 2],       
      },
    },
  answers: { 
     1: {
       id: 1,
       answerer_id: 10,
       question_id: 2,
       parent_answer_id: [] ,
       body: "throw a console.log on line 16"
     },
     2: {
       id: 2,
       answerer_id: 20,
       question_id: 1,
       parent_answer_id: [] ,
       body: "you have to use 'print' in ruby--not console.log...LOL"
     },
     3: {
       id: 3,
       answerer_id: 30,
       question_id: 1,
       parent_answer_id: 2 ,
       body: "lol get a load of this guy"
     },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    question_form: ["Question body cannot be blank"],
  },
  session: { currentUserId: 10 }
}