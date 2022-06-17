This article is about Typescript. During the weekly mingle Label A provided a mini TypeScript course and I wanted to do more research to understand what it is and what it's difference is between Typescript and Javascript. Besides Label A, Typescript is used by many companies and agencies and is often a requirement in job applications. 

> TypeScript is a strongly typed programming language that builds on JavaScript, giving you better tooling at any scale.
TypeScript is essentially a strict version of Javascript. By adding additional syntax Typescript prevents bugs and errors in you code.

## Introduction to Typescript by Label A

### Types
The first you need to know about Typescript is 'Types'. For example if you write a variable and assign it a string, Typescript will use the value you set as its type, in this case a string. You can define types by telling Typescript a variable you want to use and what type it should have:

` let a: number; ` or `let b: string;` and for example an array of strings `let f: string[] = [];`

You can also say: `let users = "Jake";` and Typescript will know 'Jake' is a string.

You can also write an object like:

```
let b: {
name: string,
age: string
};

```
Pre-defining types like this will make sure you don't make mistakes by for example assigning a string to a value that can only be a number. This also works in the case of functions:

`  let a: () => string;` is a function that returns a string.
`  let b: (parameter: string) => string;` is a function that takes a parameter as a string and returns a string.

You can even give a parameter that takes an object with types in it like this:

`   let d: (person:{id:string, name:string}) => void;`


Lastly they told us you can use objects. You define the variables and the types it's going to take like a function and and use that function to pass in the data you have like this: 

```
export type Employee = {
  name: string;
  age: number;
  city: string;
  interests: string[];
};

export function exercise0301() {
  const employee:Employee = {
    name: 'Timothy',
    age: 25,
    city: 'Amsterdam',
    interests: ['React', 'Gatsby'],
  };

```
If the object you passed does not match the interface you made it will warn you in your editor. This way errors are caught way earlier and bugs appear less often. 

Something that TypeScript also provides is an extension to types, in Javascript you have a set number of types available: `boolean, null, number, string, symbol, and undefined`. TypeScript adds `any` that accepts all forms of types `unknown` that ensures people declare the type when it's used and `never` which tells you this type could not happen and lastly `void` which returns undefined.


## Types VS Interfaces
They can both be used to extend other types and interfaces. Intersection types are used by type aliases, while interfaces need a keyword.

for example:

```
type age = {
  age: 22;
};

interface age {
  age: 22;
}
```

The difference between types and interfaces is that types are closed. This means that you can extend on interfaces by declaring it more than once.

```

interface Age {
  age: number;
}

interface Age {
  birthdate: number;
}

```
while this does not work
```

type Age = {
  age: number;
};

type Age = {
  birthdate: number;
};

```



Sources: 

- JavaScript With Syntax For Types. (z.d.). Typescript. Geraadpleegd op 17 juni 2022, van https://www.typescriptlang.org/
- Documentation - TypeScript for JavaScript Programmers. (z.d.). Typescript for Javascript Programmers. Geraadpleegd op 17 juni 2022, van https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html
- Typescript course by Label A