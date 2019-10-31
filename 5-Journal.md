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

### Tuesday

### Wednesday

### Thursday

### Friday

---

# Week 3

### Monday

### Tuesday

### Wednesday

### Thursday

### Friday