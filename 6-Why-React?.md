# Why should you use React and what is it?
In this page i'm going to describe my experience with React with you, the benefits and the cons of using it. Also why you should use a framework and the history of React.

## What is React
Stated by [this site](https://www.education-ecosystem.com/guides/programming/react-js/history)

> React is a popular open-source JavaScript library that performs data viewing with the help of HTML. It is also known as ReactJS and React.js, so don’t get confused if you read different notation in different places. As it is developed by in Facebook, it is also popularly known as “Facebook React.js.” Currently, it is maintained by the likes of Instagram, Facebook and community developers that are interested in the library.

> So, how does it work? ReactJS works as views using a component based system. The components are specified as custom HTML tags, providing easy usability. React is very useful when it comes to protecting internal components or data flows. The subcomponents cannot be directly affected with external queries, making a good choice for front-end views development. It is also very efficient in updating the HTML document with new data, making it a perfect choice for data-driven web application such as Facebook or Instagram. The library also ensures that a clean separation is made between the different components, ensuring easy maintenance and upgradation in future.

Couldn't explain it better, it's an open source framework built by Facebook. It is supposed to be blazing fast in dynamically rendering web pages. 

## Why use a framework?
### Pre-written code
JS frameworks are collections of JavaScript code libraries that provide developers with pre-written JS code to use for routine programming features and tasks—literally a framework to build websites or web applications around. ( https://skillcrush.com/2018/07/23/what-is-a-javascript-framework/ )

### Dynamic rendering
Creates a virtual DOM;When you make an update to that content, instead of rendering the entire element again, a “diffing” algorithm would create a virtual DOM map of the new content, compare it to the old one, and then only update the things that changed. (https://gomakethings.com/when-you-actually-should-use-a-javascript-framework/)
 
### Works with components
ReactJS works as views using a component based system. The components are specified as custom HTML tags, providing easy usability. React is very useful when it comes to protecting internal components or data flows. The subcomponents cannot be directly affected with external queries, making a good choice for front-end views development.

## History of React
React was first developed in 2011, when Jordan Walke, a software engineer at Facebook created the library. React is influenced by the likes of XHP which is a simple HTML component framework for PHP. The first use case of React was in Facebook’s newsfeed in 2011. Later on, it is picked up by Instagram to use it in their system. With time, React grew, and Facebook decided to make it open source in May 2013 at JSConf US. The community loved the framework so much that they also wanted a mobile version of it. Then in 2015 JSConf, React Native was announced which enabled easy development with Android and iOS deveopment. In the same year, React Native was open-sourced to help it grow. Today it's the most loved framework according to StackOverflow, it has the most stars on it's github page. 

## So what companies use React?
According to Google.com 7821 companies use React in their tech stack. including some of the largest companies on this world.
- Airbnb.
- Uber.
- Facebook.
- Netflix.
- Instagram.
- Pinterest.
- Twitter.
- reddit.

## Reacts templating engine JSX
React uses JSX as it's syntax, and it is a syntax extension to javascript. They recommend using it with React to describe what the UI should look like. JSX may remind you of a template language, but it comes with the full power of JavaScript. JSX is not a string or HTML, it's just the extension for javascript

### How to use it
To use JSX, you should install React to experience the full experience. But JSX is basically just javascript. That's why you can make a string and save it in a variable and make an element and do the same.

```javascript
const name = 'Kyle Bot';
const element = <h1>Hello, {name}</h1>;
```

To write props and such in a HTML syntax you can do it with the curly braces
```javascript
const element = <h1>Hello, {name}</h1>;
```

Because it's javascript you can't just give you HTML element a class you must give it a className, because class is already a javascript keyword.
```javascript
const element = <h1 className="title">Hello, {name}</h1>;
```

But JSX can also contain expressions
```javascript
function getGreeting(user) {
  if (user) {
    return <h1>Hello, {user}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}
```

## Pros and cons React

### Pros
- Reusable components
- States
- Virtual DOM
- Great performance
- Great community
- Easy to understand and supporting documentation
- JavaScript library

### Cons
- Steep learning curve
- Development of React itself is fast, functions will become deprecated
- JSX can be tricky for new people

## My experience with React
My experience with React can be described as a complicated. Even though i know how React works with it's components and states, it can still be quite tricky to work with. For example passing props from a child state to a parent state is just plain stupid. It's way to overcomplicated to begin with for a new developer. First you need to have a function tied to your parent render, then you need to write a handleClick function on your child you need your props to be able to passed in your child, then back to your parent, you can kinda see where i'm going with this... But some things can also be quite handy, for example the re-use for the components. Every time you need to render in a component you can just make a component with some HTML syntax in it. 

The only downside i would say that it has quite a learning curve, even if you have a pretty well developed understanding of normal javascript. Luckily the community helped me a lot and there was always an answer to a question i typed in google. With that i find it overall a pretty exciting and refreshing framework to work with. 
