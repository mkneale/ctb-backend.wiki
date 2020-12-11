# Short log from 07/12/20 to 09/12/20.

These past three days were intense in terms of laying out all the relevant infrastructure and working on a team approved MVP (minimal viable product). We came to a conclusion that our MVP, which should be ready be the end of this week should be just a simple `CRUD` app that lets you log all your 'spends' and totals up all of the expenses associated with them. It also allows to categories them and track dates of these 'spends'. 

And for the coding and tech setup I did over the past three days, there is quite a few things to list and reflect on:
 - I learned how to deploy REACT apps with Heroku making sure that Heroku preserves all the `.env` variables. It does so by keeping them as `config` variables. This will come in helpful once as a team we will decide to deploy the frontend of our work. 
 - I have successfully connected our backend to Atlas Server keeping it in a cloud. I have also made sure to create two separate databases within it, one for use another for testing purposes. 
 - I have learned how to use basic functionality of `cypress` and has also introduced Ben to it. With that, I completed the tickets I was working on with creation of integration tests using `cypress`.
 - I also made sure to test drive `spendSchema` in the backend with the use of `jest`.

# Outcomes and Learning plans.

With these past three days being plentiful of enforcing my understanding of `node.js` and `REACT` and incorporating new technologies and aspects into it (i.e. making use of cloud based data solutions and learning how to use `cypress`), I am really striving to further deepen my ability to better test drive my code within the tech stack we are working, i.e. M.E.R.N (MongoDB, ExpressJs, ReactJs and NodeJs).

# Short log from 10/12/20 to 11/12/20.

These past two days were intense in terms of completing the actual `MPV` and expanding it further. As a team we managed to create complete part of having a `CRUD` page for users `spends`. We have also successfully added same functionality for monthly spends and now are working through authentication system. As of the time of writing the reflection (Friday evening) sing up functionality has been completed and log in is partially created (backend done). 

As for the coding and tech setup I personally contributed over the past two days, the list is following:
 - Together with Lorna I created a front and backend features for monthly expenses, 
 - Worked on a backend for deleting and patching spends,
 - I have created both, frontend and backend elements for making sure that you can only sign up with a unique email address, 
 - Fixed numerous frontend and backend bugs, i.e. listing spends and expenses in desired order or formatting dates and currencies of users inputs. 
 - I learned how to deploy `node.js` backend API to Heroku,
 - I learned and applied custom Routing within `REACT` frontend to the project. 
 - Updated and further learned about cypress testing.

# Outcomes and Learning plans.

The time I spend in this sprint really well filled in my goals for development from the earlier part of the week. I learned a lot about correct routing in `REACT` and feel more confident with it now. As for the overall reflection on the project, now it really is time to gain momentum, finish up the authentication feature, tweak the `expenses` functionality and increase the test coverage.