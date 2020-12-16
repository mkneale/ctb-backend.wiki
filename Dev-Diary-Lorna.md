# Day 1, 7th December 2020

Today was primarily about orientating ourselves and setting up. We mob installed our software and dependencies, decided on the MVP and wrote up the user stories. We also mocked up the frontend of the MVC using Balsamiq and set up the Wiki. 

# Day 2, 8th December 2020

Overnight, Ben had written up the API endpoints. He also told us about dividing tickets 'vertically' rather than 'horizontally' so that a person has complete ownership of a ticket from back to front. We started the day with sorting out the first tickets and I went on a team with Heather and Krzysztof in order to allow us to add a new spend to the database. We began with Krzysztof showing us how he'd just learned to set up a database linking it to the .env file. A useful article on the subject is [here](https://forum.freecodecamp.org/t/how-to-store-a-mongodb-username-and-password-persistently-using-dotenv/50994)

We then moved on to testing the database schema. Krzysztof had learned about Jest in the previous project and we adapted those tests to fit our new tasks. I learned a couple of new things. Firstly, the use of 'done' within an asynchronous function in Jest e.g.

```
it('returns all the records', function(done) {
    Spend.find(function(error, spends) {
      expect(error).toBeNull();
      expect(spends).toEqual([]);
      done();
    })
```
Done is used here basically suspending the error until after the function is completed when it makes sure that any error is thrown and we know about it rather than being hidden in away in the function. Admittedly, I need to become a bit clearer on it as it also involves promises. 

Later on, we worked on the Spend component in the backend which was reasonably straightforward. After this we moved onto the frontend.  Krzysztof was needed to help with a problem in the other half of the team, so Heather and I made an attempt at understanding the code and making some changes. However, I was finding it tricky to extract the code we didn't need and to understand how the even handler was working.  After a break for dinner, I returned to the task and managed to send a 'spend' to the database successfully. Part of thehe code is below:

```
function NewSpend(){

      const [date, setDate] = useState("");
      const [spend, setSpend] = useState("");
      const [cat, setCat] = useState("");
      const [cost, setCost] = useState("");




      function refreshPage() {
        window.location.reload(false);
      }

      const handleSubmit = (evt) => {
          console.log("handleSubmit is fired");
          evt.preventDefault();
          setDate(date);
          setSpend(spend);
          setCat(cat);
          setCost(cost);
           postSpend(date, spend, cat, cost);
           console.log("spend posted")
           //refreshPage();
      }

      async function postSpend(date, spend, cat, cost) {
          const url = 'http://localhost:3080/spends'
          await fetch(url, {
            method: 'POST',
            mode: 'cors',
            body: JSON.stringify({dateSpent: date, itemSpent: spend, itemCat: cat, itemCost: cost}),
            headers: {'Content-Type': 'application/json'},
           })
          .then(function(resp) { return resp.json() }) // Convert data to json
          .then(function(data) {
            console.log('Success', data);
          })
          .catch(function(error) {
          });
          }

```

### Outcome: 
I have successfully completed a ticket learning about how data is picked up from a form to comprise the post request. I also found Ben's explanation of 'vertical' splitting of work tasks to be novel. 

# Day 3, 9th December 2020
Today was more challenging. I was working with Heather and we were tasked to put the 'single spend' component onto the front page. I have to admit that I was taking a bottom up approach- build the smallest component first. However, I later discovered that I really needed to have a top down approach for the sake of props. This fundamental misunderstanding took up time and Melissa, who we had joined during the afternoon, ended up coding it quickly.

Later on, we picked up the ticket to build the modal for the 'add a spend' which we had decided would look better as a pop-up rather than a page of its own. I tried a couple of different tutorials which didn't work until I found the [following](https://blog.bitsrc.io/build-a-simple-modal-component-with-react-16decdc111a6).

It's actually reasonably straightforward. You are coding a modal within the component in which it will appear and are simply altering its shown state.

I also used Bootstrap to style tables for the first time. 

### Outcome
I felt happier knowing I had again contributed to the team with the modal and table styling. The next step will be to test the modal using Cypress.

# Day 4, 10th December 2020
Spent the afternoon editing the 'spends' log. This involved the backend for editing, the React layout and the modal form. 

# Day 5, 11th December 2020
Worked with Krzysztof on copying over the the frontend of Expenses. We had a couple of blockers relating to the controller but Ben was able to guide us on this.

Spent the evening working on the CSS of the site. Started by researching colour psychology. Examples of how this is used by brands are below: 

![Chart showing how colour is used by brands to convey meaning](https://www.fermanaghenterprise.com/wp-content/uploads/2018/03/5-17-emotion.png)

I decided on yellow(gold) and purple to convey wealth and wisdom. I worked through the modals making sure they were properly set up for Bootstrap.

# Day 7, 13th December 2020
I returned to the CSS to fix some misbehaving buttons which were moving position on hover.  I found this was related to how I had centred them. I also gave the buttons a darker colour on hover to upgrade the user experience. The site was not responsive so I used media queries to set up break points for small mobile, regular mobile, I-pad, desktop and large screens. Lastly, due to other changes, the hamburger menu had stopped working so I fixed this issue and it drops down again as intended at smaller sizes. 

# Day 8, 14th December 2020
The morning was spent planning the last sprint. The afternoon, I spent with Giorgio as we were tasked with creating a graph showing the monthly expenses. We used chart-react-2. Admittedly, we did struggle quite a bit until I found the [following tutorial](https://www.youtube.com/watch?v=A5KaLpqzRi4) which I was able to follow enough to get our own graph showing on the page. However, it was any data as we were struggling to get the data out of the objects via props. I worked quite late tonight but had to eventually retire.


# Day 9, 15th December 2020
I worked with Ben who helped me through getting the props to cascade down several levels from the parent component to the bar chart component. This gave us the data in the graph showing the purchases versus costs. However, it was pointed out that we really wanted to know how much was spent in each category. So Ben, Giorgio and myself worked on getting the data in the categories to firstly make an object that held a list of categories as keys and list of added up costs as the values. Full credit needs to go to Ben for the elegant solution below:

```
let spendsByCategory = {};

  props.items[0].map((item) => spendsByCategory[item.itemCat] = 0);
  props.items[0].map((item) => spendsByCategory[item.itemCat] = (spendsByCategory[item.itemCat] + parseFloat(item.itemCost)) );

```

# Day 10, 16th December 2020
Today, it was more a matter of small adjustments. I worked on the CSS with Melissa to make the spends in the spending log align nicely. 
I also went back to the bar graph where I made it so that the chart y-axis started at 0, rather than the smallest of the given totals.
```
options={{
     legend: {
       display: false
     },
     scales: {
       yAxes: [{
         ticks: {
            min: 0,
            stepSize: 5
          }
        }]
       }
   }}
```

Later on, Heather had made a new logo for the team and so I inserted this into the css and made some sizing adjustments based on feedback.
### Outcome
All that seems largely left is to prep for the presentation on Friday. We have a dry run tomorrow afternoon at 2.15pm.