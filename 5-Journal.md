# Week 1

### Monday
I started off Monday with going to the Tropenmuseum. Once arrived we got a small tour of the museum and some explanation on why we were there. We also were able to walk through the museum for a couple hours, it was really interesting. 

In the afternoon we got a presentation on how to use SparQL and connect to the database from the NMVW. We also got to meet Cindy and Ivo, who will be helping us in our tech track.

### Tuesday
Tuesday we were able to work on our assignment. As the first assignment was choosing the framework you wanted to work with. 
**The choices we had:**
- Vue
- React
- Ember
- Svelte
- Wild West (Make your own framework)
I decided to use React. Our next assignment was researching the framework i chose, you can find this research [here](https://github.com/kylebot0/frontend-applications/wiki/1-Research). A short summary could be on the benefits of using React and why is it good? Well, React is beneficial in multiple ways, one of which is the virtual DOM. More of that is in the next chapter [on why to use React](https://github.com/kylebot0/frontend-applications/wiki/6-Why-React%3F).

### Wednesday
On Wednesday i decided to follow a tutorial regarding React and we had to make a concept. In the morning we had 30 minutes to come up with a concept, i'm not gonna go in too much detail so if you want to know more check the chapter "Concept". After that we had to pitch it to Cindy. She thought it was a good idea, but it needed some tweaking.

The tweaking included:
- Making not only a timeline but also some kind of indication with history (ex. before or after Napoleon).
- Searching for items you can actually tell from which time they come.

After i made a concept i decided to watch a crash course with a length of around 1 hour and 30 minutes. I learned a lot from it including how to use components, JSX itself, states and how to pass data to components. After i watched the video i decided to try some myself.

I copied the basic React composition with
```
-npx install -g create-react-app
```
and played around with some components. I didn't do too much work this day except learning React.

And in the afternoon we had a presentation from Ivo, regarding SparQL and the data stories and how to combine data to actually get something usefull.

### Thursday
Thursday wasn't really a productive day to say atleast. To keep it short, i played around with React some more but it was pretty difficult. It took me an entire day to figure out how to pass props to components and states. In which i broke my application, not a single time, but a lot of times, too much to keep a track off.

I also experimented with some SparQL, atleast something went right this day. I came up with multiple query's that contained a date, title and a picture of an object. It's still completely random what item it chooses but it works, kinda...

```
 PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX dc: <http://purl.org/dc/elements/1.1/>
        PREFIX dct: <http://purl.org/dc/terms/>
        PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
        PREFIX edm: <http://www.europeana.eu/schemas/edm/>
        PREFIX foaf: <http://xmlns.com/foaf/0.1/>

        SELECT ?title ?date ?imgUrl WHERE {
        ?cho dct:created ?date ;
        edm:isShownBy ?imgUrl ;
        dc:title ?title .
        } 
        LIMIT 10
```
It's a basic query and i'm sure it will get refined in the near future.

### Friday
I wasn't able to do a lot on Friday due to some personal problems. But i tried to do some more refining on my query. Eventually i came up with this query:
```
 PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
        PREFIX dc: <http://purl.org/dc/elements/1.1/>
        PREFIX dct: <http://purl.org/dc/terms/>
        PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
        PREFIX edm: <http://www.europeana.eu/schemas/edm/>
        PREFIX foaf: <http://xmlns.com/foaf/0.1/>

        SELECT ?title ?date ?imgUrl WHERE {
        ?cho dct:created ?date ;
        edm:isShownBy ?imgUrl ;
        dc:title ?title .
        FILTER (xsd:integer(?date)) .
        FILTER langMatches(lang(?title), "ned") .
        } 
        LIMIT 100
```
This fetches the same data i already had on Thursday, but with some tweaks. Instead of telling SparQL hey fetch me all of the object with a random and "dirty" date it now fetches pure integers only, next to that i also got the title in English sometimes. I didn't want that so i had to filter those out of there and select the Dutch title.

---

# Week 2

### Monday
Monday i started with a fresh mindset and decided to get a lot of work done. Which i did. First of i started to get the data from the SparQL query in my application. Thanks to Laurens that was pretty easily done. It fetches from the endpoint we got and runs the query on it.
```javascript
fetch(url + "?query=" + encodeURIComponent(query) + "&format=json")
        .then(res => res.json())
        .then(json => {
```

I got the data rendered in the application aswell, using the states. First i get the data from the query then i do a
```javascript
this.setState({
      render: {
            title: results.title.value,
            imgUrl: results.imgUrl.value
              }
          });
```
This tells the application to save it in a state, i decided i had to save it in my main App.js. Since it probably would come in handy as a global variable. Then i told a child component name Item.js to render te data in using 
```
<h1 render={this.props.render.title}
```
Which worked!!! I finally got the data rendered in my application. The only problem i noticed was that sometimes an item would get a copyrighted image, which isn't handy because you can't tell what the item is.

I then also started working on a timeline using plain html and css. Instead of the original timeline that's shown in concept on my wiki, i decided to make dots. This is due to the time i had, and it would take a lot longer to make something similar in concept.

### Tuesday
Tuesday i started to make real progress. The last day i got the rendering of an item to work. But instead i wanted to ofcourse render in multiple items. I got routing to work and instead of showing the item directly i wanted to make it so you first get on a home page and then see an item. Besides that i also wanted to make the page quick and responsive. So an important choice i made is running the query when on the homepage and then starting the game. This saved a lot of time rendering the page. Next to that i wanted the copyright pictures gone and found out that each of those pictures contained the same link to the image. I figured i could probably do this in SparQL, but learning more SparQL could take a lot of time and i didn't want to gamble that. SO instead i decided to stick with JavaScript. This is the script i came up with
```javascript
fetch(url + "?query=" + encodeURIComponent(query) + "&format=json")
        .then(res => res.json())
        .then(json => {
          const copyrightUrl =
            "http://collectie.wereldculturen.nl/cc/imageproxy.ashx?server=localhost&port=17581&filename=images/CopyRightImage.jpg";
          let results = json.results.bindings;
          let itemArray = [];
          for (let i = 0; i < results.length; i++) {
            results[i].date.value = parseInt(results[i].date.value);
            if (results[i].imgUrl.value == copyrightUrl) {
              delete results[i];
            }
          }

          for (let i = 0; i < 10; i++) {
            var item = results[Math.floor(Math.random() * results.length)];
            itemArray.push(item);
          }
          this.setState({
            itemArray: itemArray.filter(Boolean)
          });
```
It might take a minute to see how all of this works, but i'm going to make it simple and divide it in steps.

1. First i make sure to make an itemArray to store all of the items in and loop over all of the items. The loop gives me 10 items and parses the date to an actual integer and date. Then i compare the items in the array to the copyrighted URL, if they match then i should delete the entry in the array.
```javascript
let itemArray = [];
          for (let i = 0; i < results.length; i++) {
            results[i].date.value = parseInt(results[i].date.value);
            if (results[i].imgUrl.value == copyrightUrl) {
              delete results[i];
            }
          }
```
2. The next part is to make sure the item enters the array.
```javascript
for (let i = 0; i < 10; i++) {
            var item = results[Math.floor(Math.random() * results.length)];
            itemArray.push(item);
          }
```
3. At last i can set it in a state, but because i delete an entry if it contains the copyrighted image, it leaves a blank spot of undefined. I have to filter those results out, i do that with the built in filter() option.
```javascript
this.setState({
            itemArray: itemArray.filter(Boolean)
          });
```
### Wednesday
Next i started working on actually skipping through the array of items and rendering that data. I also got a timeline working that offsets the original date and creates a ton of other dates within a 50 integer range. It's basically a date parser. There are still some bugs with it but it works, for now.
```javascript
offsetDate(date) {
             let dateArray = [];
              for (let i = 0; i < 9; i++) {
                //Offset van -50 tot max 50
                let min = Math.ceil(-50);
                let max = Math.floor(50);
                let offset = Math.floor(Math.random() * (max - min + 1)) + min;
                if (date > 1963) {
                  offset = Math.floor(offset / 2);
                  let dateMax = date + offset;
                  console.log(dateMax);
                  if (dateMax > 2019) {
                    date = 2019;
                    dateArray.push(date - Math.floor(Math.random() * 50 + 1));
                  } else {
                    dateArray.push(date + offset);
                  }
                } else {
                  dateArray.push(date + offset);
                }
              }
              dateArray.push(date);
              dateArray.sort(function(a, b) {
                return a - b;
              });
              return dateArray;
         }
```

I'm not gonna go in too much detail here, but it basically gets date and creates 9 other dates around it and stores it in an array, along with the actual date. Then it sorts it from low to high and stores it back in the array.

Then i had a couple of difficult choices:
1. I could go ahead and map the array in the timeline, but i wasn't able to click on it.
2. A second option would be to pass this function to every date in the item array when you are on the home page.
3. A third could be to just plainly write it out.

Eventually i chose the third option, this is because i want to be in full control of what happens because all of this is kinda new to me. And i want to be able to just pass value in them and be able to execute a function when clicked.

Lastly i learned the React lifecycle, and what certain functions in React are able to do and where to place them. I recommend learning this after you can get data rendered because it's quite complex. First i make in every component an empty state, including the app.js timeline.js and item.js. I do all of that in the constructor class in the component, this will be executed first before every other function. Then i run a componentDidMount() this tells React to fire this if the component has mounted in the DOM. Most of the time you set a certain state in this. Then you have a 
```javascript
static getDerivedStateFromProps(props, state) {}
```
This tells the app to fire this function if a certain state changes, you use this most of the time when you want your child component to pass props to your parent component. When it changes it triggers a re-render with the updated state. It's important to know that it doesn't refresh the page, but instead refreshes the component.

A big mistake was not knowing what a static does in javascript. It's basically a private function / class that really doesn't like to share information....

### Thursday
This day mostly contained a lot of documentation, i though most of my app was finished. I tried to add some more items but they prove to be quite difficult. Next to that i wrote a new chapter in this wiki called [why to use react?](https://github.com/kylebot0/frontend-applications/wiki/6-Why-React%3F).
I also edited the readme to be more precise on what my application can do.

### Friday
Yeah i just hope i get a good grade :)
