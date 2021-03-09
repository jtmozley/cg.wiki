# JavaScript/ReactJS Code Style Guide

The purpose of this style guide is to convey a set of standards for which our code will be written and organized. The ultimate goal is shipping simple and clear code.

## Table of Contents
* [Desctructuring](https://github.com/jtmozley/cg/wiki/Code-Style-Guide#destructuring)
* [Functions](https://github.com/jtmozley/cg/wiki/Code-Style-Guide#functions)
* [Components](https://github.com/jtmozley/cg/wiki/Code-Style-Guide#components)

### Desctructuring

###### Arrays
If a specific index is known destructuring is preferred
```
const arr = ['A', 'B', 'C'];

const [firstLetter, secondLetter] = arr;
```
###### Objects
Avoiding repeats to the object reference is best handled by destructuring
```
const obj = {
   firstName: 'John',
   lastName: 'Smith',
};

const { firstName, lastName } = obj;
```

### Functions
Use ES6 arrow functions instead of ES5 function declarations
```
const myFunction = () => {
   // ...
}
```

### Components
Preference is given to ES6 style function components over class based wherever possible
```
const MyComponent = () => {
   return (
      // ...
   )
}
```

### Component Props
Like object destructuring component props can be destructured 
```
const MyComponent = () => {
   return (
      // ...
   )
}
```