# Research
First when we started the course, we had to pick a framework. My framework of choice was React. My React team and i decided that before we would start learning React, that it would be wise to get some knowledge about it first. 
**_This is not only my research but also from my team_**

## JSX (Javascript xml)
JSX is zowel geen String als HTML. 
JSX is een syntax uitbreiding op javascript en lijkt een beetje op een templating Engine. JSX helpt je bij het schrijven van HTML binnen react. 

Jsx in react is niet verplicht. 
De meeste mensen kiezen ervoor om met JSX te werken omdat JSX als een visuele hulpmiddel dient wanneer je binnen javascript werkt. 

JSX word uiteindelijk gecompileerd naar javascript.
Dit houdt dus in dat je conditionele logica kan gebruiken binnen jsx

JSX representeert objecten. 

### Populariteit
Benefits:
- Clean programming
- Strong community (loads of packages)
- Fast performance (virtual dom)
- Popularity:
- Ranks #3 in most popular frameworks (2018)
- Ranks #2 in most loved frameworks/libraries/tools
- Ranks #1 in most wanted frameworks/libraries/tools
- stateofjs.com survey (2018):
- 64.8% used React and would use it again
- 6.7% of users would not use it again 

## Virtual DOM
### Real DOM vs virtual DOM
De real DOM is de normale DOM die wordt ingeladen als je een webpagina laadt. React heeft een virtuele DOM, dit houdt in dat wanneer je een state aanmaakt in React dat die state kan veranderen. Elke keer wanneer iets de state update, dan update alleen de virtual DOM en niet de real DOM. 


### Render
render () is waar de UI wordt bijgewerkt en weergegeven. render () functie is het punt van binnenkomst waar de boom met React-elementen wordt gemaakt. Wanneer een status of object binnen de component wordt bijgewerkt, retourneert render () een andere structuur met React-elementen. Als de setState () binnen het component gebruikt wordt, detecteert React onmiddellijk de statusverandering en wordt de component opnieuw weergegeven.



## Separation of rendering & logic

Deze react guide legt alles duidelijk uit op het gebied van rendering & logic, dus je kunt eigenlijk beter deze guide volgen

Rendering en logic liggen dichtbij elkaar in React.
Elements zijn de kleinste bouwblokken binnen React applicaties.
“Unlike browser DOM elements, React elements are plain objects, and are cheap to create. React DOM takes care of updating the DOM to match the React elements.”
React elements zijn immutable, wanneer ze gecreëerd worden kun je hierna niet meer de attributen of children aanpassen
React update alleen de data/elementen die veranderd zijn sinds de vorige update.


### Voordelen React:
- Virtual DOM maakt de UX een stuk makkelijker, hierdoor kunnen developers er sneller in werken.
- In react kan je werken met components, wat dus ervoor zorgt dat veranderingen op de child, geen invloed hebben op de parent.

### Nadelen React:
- Veel boilerplate code nodig om een project op te zetten.
- React leunt op JSX, hiervoor is wat meer kennis voor nodig dan Vue bijvoorbeeld.
### Voordelen Vue:
- De boilerplate van vue is maar 18kb, erg klein dus.
### Nadelen Vue:
- Is over het algemeen wat makkelijker te leren dan React.


## React Components

React is een declaratieve, efficiënte en flexibele JavaScript-bibliotheek om gebruikersinterfaces te bouwen. Hiermee kan je complexe UI's samenstellen uit kleine en geïsoleerde stukjes code die "componenten" worden genoemd.

Een component neemt parameters op, genaamd props (kort voor 'properties'), en als dit uitgevoerd wordt dan krijg je een hiërarchische lay-out die verdeeld wordt in content blokken. De uitvoering wordt gedaan door de render methode.

### React & het MVC verhaal
Wat is MVC?
MVC is een design pattern gebruikt in webtoepassingen en software om systeemlogica op te delen in 3 “interconnected” elementen.

### Model
The central component of the pattern. It is the application's dynamic data structure, independent of the user interface.[5] It directly manages the data, logic and rules of the application.
View
Any representation of information such as a chart, diagram or table. Multiple views of the same information are possible, such as a bar chart for management and a tabular view for accountants.
Controller
Accepts input and converts it to commands for the model or view.[6]


### Hoe verschilt MVC met de architectuur van React
React maakt gebruik van een architectuur genaamd FLUX. 
Flux werkt iets anders dan het MVC model, maar er zijn wel veel overeenkomsten. De developers van React beweren dat het model niet MVC is, maar vele ontwikkelaars beweren juist dat dit een van de eerste juist geïmplementeerde MCV modellen is. 

### Het belangrijkste verschil is het volgende:

MVC:


FLUX: “Here, view talks to a component called Dispatcher through actions. Actions are generated through user-generated events like click or keypress. Dispatcher figures out what data this action needs to update and sends it to the Application Store for further processing. Application Store contains all the state information of the application. It can also communicate with the server for updates. Updates to the store are listened by the View which in turn updates itself.”

## Waarom Frameworks ?

### Voorgeschreven code
JS frameworks are collections of JavaScript code libraries that provide developers with pre-written JS code to use for routine programming features and tasks—literally a framework to build websites or web applications around. ( https://skillcrush.com/2018/07/23/what-is-a-javascript-framework/ ) 

### Makkelijk te updaten
Creëert een Virtual DOM;
When you make an update to that content, instead of rendering the entire element again, a “diffing” algorithm would create a virtual DOM map of the new content, compare it to the old one, and then only update the things that changed. (https://gomakethings.com/when-you-actually-should-use-a-javascript-framework/)

### Werkt met Modules
Losse stukken code die aangeroepen worden. Iets aanpassen breekt niet de hele code. 

