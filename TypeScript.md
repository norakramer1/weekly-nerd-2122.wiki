This article is about Typescript. During the weekly mingle Label A provided a mini TypeScript course and I wanted to do more research to understand what it is and what it's difference is between Typescript and Javascript. Besides Label A, Typescript is used by many companies and agencies and is often a requirement in job applications. 

> TypeScript is a strongly typed programming language that builds on JavaScript, giving you better tooling at any scale.
TypeScript is essentially a strict version of Javascript. By adding additional syntax Typescript prevents bugs and errors in you code.

## Introduction to Typescript

### Types
The first you need to know about Typescript is 'Types'. For example if you write a variable and assign it a string, Typescript will use the value you set as it's type, in this case a string. You can define types by telling Typescript a variable you want to use and what type it should have:

` let a: number; ` or `let b: string;` and for example an array of strings `let f: string[] = [];`



This also works for objects:

```
const employee = {
  name: "Hayes",
  id: 0,
};


Sources: 

- JavaScript With Syntax For Types. (z.d.). Typescript. Geraadpleegd op 17 juni 2022, van https://www.typescriptlang.org/
- Documentation - TypeScript for JavaScript Programmers. (z.d.). Typescript for Javascript Programmers. Geraadpleegd op 17 juni 2022, van https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html