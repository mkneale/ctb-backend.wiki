## Monday

Got the newest members of the team up to speed and set out some ways of working and lessons learned from the previous project.  This included things like using branches and PR's often.  We decided on the focus of the project after a pitch from Lorna.

As a mob we created tickets for the set up tasks on a trello board, wrote user stories and designed the UI in Balsamic.  This gave the whole team a good understanding of the task at hand.  We agreed what stories would for the MVP after discussion with Leo.

We then mobbed on all of the set up tasks so that we all had access to the github repos and they had working node/express and react apps in.

## Tuesday

We mobbed on the database schema and got the first API endpoint built and tested with postman.  We also worked out how to connect to MongoDB Atlas in the cloud for both testing and production.  This involved the use of .env files to secure our BD access details.

We split into 2 teams and started on the first 2 tickets.  On team built the "Add" function and the other team worked on the totals.  I worked on the totals part.  We had some issues with async functions but got this resolved with some assistance from Leo the next day.  In trying to solve this I learned a lot about Javascript promises and async stuff.

## Wednesday

Sorted the totals issue and got it all PR'd, reviewed and merged.  Decided on a modal to display the add component (which Lorna completed).
By the end of the day we had most of the MVP complete.

I spent some time documenting the APIs so that we all had a good understanding of the requirements and what the shape of the data in the responses would look like.

## Thursday

We did some work together to make sure that we had a good component structure and reflected that in the folder structure. I had watched some videos on this that made different points about what is often done, what is considered best practice and some other ideas so I contributed some of these to the discussion.

## Friday

Worked solo then helped one of the other teams with the API. Also provided a steer on how to set up the react-router part.

## Saturday and Sunday

Worked on the login tickets and sorted all of the security.  Added/changed API routes to accommodate users.  This was quite good to work solo on as I knew the localStorage concept from the last project and knew that it could be better implimneted here if we kept to a better parent and child structure in the "pages"

## Monday

We had a retro which was good.  Similar points raise from everybody which highlighted how well we were working as a team.

We then spent a good portion of the morning getting out latest merges in order and planning out more stories for the feature we were going to add in the next sprint.  Krzysztof had done some work in Balsamic that helped the team visualise the new features. 

Krzysztof and I worked on the archive section and had some fun working out the logic.  We worked on in the evening to resolve the remaining issues and completed the feature.

## Tuesday

Started early and added month names to the modals.  Helped with the bar chart things and later came back to help change it over to display categories.  This had us stumped for a while as we got caught up in arrays but then we reminded ourselves that Javascript likes objects so we built an object with the categories as keys and updated the values.  A minor frustration here was that += didn't work and the alternative looked clunky but did work.  In the end it was only 3 lines of code to complete the whole task!

## Wednesday

As we have a working app we worked on deploying both the backend and frontend to Heroku.  The backend deployment took some changes to the app.js and bin/www files to resolve.  It proved useful that we had set up a staging branch below main as we could then use main just for deploying prod code to Heroku.  The react frontend needed the dotenv adding as a dependancy and we then changed all of the API fetch URLs to use the .env value.  It was really cool to get it working and get the project hosted.