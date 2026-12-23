# React Learning Journey

The projects I built while learning React, in order. Each one is on its own branch.

| Branch | Project | Focus |
|---|---|---|
| [`01-task-cards`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/01-task-cards) | Task cards | Components |
| [`02-react-concepts-cards`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/02-react-concepts-cards) | Concept cards | Components |
| [`03-expense-tracker`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/03-expense-tracker) | Expense tracker | State and forms |
| [`04-goal-tracker-app`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/04-goal-tracker-app) | Goal tracker | Lists |
| [`05-investment-calculator`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/05-investment-calculator) | Investment calculator | Forms |
| [`06-name-adding`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/06-name-adding) | Name list | Forms |
| [`07-login-page-with-context-api-and-reducer`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/07-login-page-with-context-api-and-reducer) | Login page | Context and reducers |
| [`08-food-order-app-with-context-api-and-reducer`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/08-food-order-app-with-context-api-and-reducer) | Food ordering | Context and reducers |
| [`09-task-manager-with-http-requests-and-hooks`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/09-task-manager-with-http-requests-and-hooks) | Task manager | Requests and custom hooks |
| [`10-user-input-authentication-with-hooks`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/10-user-input-authentication-with-hooks) | Form validation | Custom hooks |
| [`11-food-order-app-with-contextAPI-reducer-http-requests`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/11-food-order-app-with-contextAPI-reducer-http-requests) | Food ordering, with a server | Requests |
| [`12-redux-basics`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/12-redux-basics) | Redux basics | Redux |
| [`13-store-app-using-redux-and-action-creator-thunk-in-requests`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/13-store-app-using-redux-and-action-creator-thunk-in-requests) | Store | Redux with thunks |
| [`14-event-hanlder-with-route+authentication+token`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/14-event-hanlder-with-route%2Bauthentication%2Btoken) | Meetups | Next.js with MongoDB |
| [`15-meetups-handler-using-nextjs`](https://github.com/MINALOTFY10/React.js-Learning-Journey/tree/15-meetups-handler-using-nextjs) | Events site | Routing, sign-in and tokens |

## Run one

```bash
git clone --branch 03-expense-tracker https://github.com/MINALOTFY10/React.js-Learning-Journey.git
cd React.js-Learning-Journey
npm install
npm start
```

A few need something different:

- **11 and 13** saved data in my own Firebase databases, which are switched off. Use the address of your own database.
- **14** is a Next.js app, so start it with `npm run dev`. It needs a MongoDB database.
- **15** has a `backend` and a `frontend` folder. Run `npm install` and `npm start` in both.

The names of branches 14 and 15 are swapped: 14 holds the meetups app and 15 the events site.
