<h1 id="typescript">TypeScript :man_technologist:</h1>

<img src="assets/Typescript.png" align="left" alt="Typescript Logo" width="100"/>

In this part of the course we will learn TypeScript.
TypeScript is a wrapper for JavaScript that expands on it and adds the concept of "Static Typing" (Hence the name **Type**Script),
Which allows for type-checking during compilation time. So for example when trying to multiply two supposed number variables,
the compiler will actually check and validate that they are both of the type "number".
Eventually all TypeScript code is translated back into JavaScript via a JavaScript Transpiler.

<h2 id="table-of-contents">:scroll: Table of Contents</h2>

- [TypeScript :man_technologist:](#typescript)
  - [:scroll: Table of Contents](#table-of-contents)
  - [:books: Resources](#resources)
  - [:clipboard: Topics](#topics)
  - [:dart: Assignments](#assignments)
    - [:dart: Assignment 1 - The Zoo](#assignment-1)
    - [:dart: Assignment 2 - Real world exercise](#assignment-2)
    - [:dart: ★ Assignment 3 (Bonus) - Custom Utility Types](#assignment-bonus)

<h2 id="resources">:books: Resources</h2>

- [TypeScript for the New Programmer](https://www.typescriptlang.org/docs/handbook/typescript-from-scratch.html) - An overview about TypeScript.
- [TypeScript official documentation](https://www.typescriptlang.org/docs/) - The official documentation for TypeScript. It is very comprehensive and covers everything TypeScript. Follow the topics so you don't get lost.
- [TypeScript Crash Course video tutorial](https://www.youtube.com/watch?v=BCg4U1FzODs) - A great video tutorial that covers the basics of TypeScript (1hr).
- [TypeScript Course for Beginners video tutorial](https://www.youtube.com/watch?v=BwuLxPH8IDs) - A more in depth video tutorial that covers TypeScript (3hrs).
- [TypeScript Cheat Sheets](https://www.typescriptlang.org/cheatsheets) - A collection of cheat sheets for TypeScript.

:information_source: *Use [this](https://typescript-exercises.github.io/) to practice Typescript with simple exercises.*

<h2 id="topics">:clipboard: Topics</h2>

- Basic Types
  - Boolean
  - Number
  - String
  - Array
  - Enum
  - Unknown
  - Any
  - Void
  - Never
  - Null
  - Undefined

- Functions
  - Function Types
  - Optional Parameters
  - Default Parameters
  - Generics

- Type assertion
  - `as`
  - `<type>`

- Type Operators and Guards
  - `type`
  - `typeof`
  - `instanceof`
  - `in`
  - `keyof`
  - Primitive Types
  - Object Literal Types
  - Tuple Types
  - Union Types
  - Intersection Types
  - Type Indexing
  - Type from Value
  - Type from Function Return

- Utility Types
  - Partial
  - Required
  - Readonly
  - Pick
  - Omit
  - Extract
  - Exclude
  - Record

- Interfaces
  - Optional Properties
  - Function Types
  - Indexable Types
  - Extending Interfaces
  - Generics

- Classes
  - Optional Properties
  - Function Types
  - Default Parameters
  - Existence Modifiers
  - Static Properties
  - Abstract Classes
  - Inheritance
  - Generics

★ *Feel free to search the MDN Web Docs or other resources for more information on any of the topics.*

<h2 id="assignments">:dart: Assignments</h2>

<h3 id="assignment-1"> :dart: Assignment 1 - The Zoo</h3>

In this assignment we will build a zoo full of animals.

Base class: Animal - Every other animal class will extend this one. It will contain all the basic traits/qualities that all animals share.

The Animal class will contain the following **properties**:

- Age - number
- Name - string
- Carnivore - boolean
- Category - "Mammal" or "Reptile" or "Bird" or "Fish" or "Amphibian" or "Insect".

And the following **methods**:

- Eat - Will receive "meat" or "vegetables" and print to the console: "The animal is eating meat/vegetables". Should validate that the animal is a carnivore before eating meat and not a carnivore before eating vegetables.

Create Classes that extend the Animal class for the following animals:

- Lion
- Tuna
- Snake
- Eagle
- Bee
- Frog

1) Create all the classes and make sure they extend the Animal class.
2) Add a unique property to each animal class. Each property should be of a different type.
3) Add one Generic function to the Animal class. The function should receive a value and print its type to the console.
4) Create an array of Animals and add one of each animal to it.
5) Loop over the array and print the name and category of each animal. As well as the unique property of each animal.

Things to keep in mind:

- Make sure to use the correct types for each property, function parameter and function return value.
- Create interfaces for each class and use them where needed.
- Use the correct type operators and guards where needed.
- Use the correct utility types where needed.
- Use the correct generics where needed.

<h3 id="assignment-2"> :dart: Assignment 2 - Real world assignment</h3>

Lets cover a more realistic example of using TypeScript. Building a server that communicates with a database.

Setup:

1) Initialize a new NodeJS project.
2) Install express and mongoose (install the types where applicable, as dev dependencies).
3) Create three files in the root of the project:
   - `server.ts`: will contain the server code.
   - `database.ts`: will contain the Model and DB logic.
   - `interface.ts`: will contain the interfaces for the app.

The database will contain the following basic data about users:

- `_id` - ObjectId
- `name` - string
- `age` - number
- `sex` - string ("male" or "female")

The server will be a simple REST API that will contain the following routes:

- GET `/users?name=<name>&age=<age>%sex=<sex>` - Will return a list of users filtered by the query parameters.
- POST `/users` - Will create a new user and return it.
- PUT `/users/:id` - Will update a user by id and return it (update data will be in the request body).
- DELETE `/users/:id` - Will delete a user by id and return it.

Things to keep in mind:

- Write an interface for the user object and use it where needed.
- Use the User interface when creating the mongoose model.
- Write new interfaces for each request body/query and use them where needed.
- Use Utility types for deriving the request body/query interfaces from the User interface.
- Use the correct types for each property, function parameter and function return value.
- Include default `createdAt` and `updatedAt` properties in the User interface.
- The `_id` property should be of type `ObjectId`. Perform the necessary cast when receiving the object from the request body/query.

<h3 id="assignment-bonus">:dart: ★ Assignment 3 (Bonus) - Custom Utility Types</h3>

Create a new simple project with the following custom utility types:

- `Merge` - Will receive two Object Types and return a new Object Type that includes all the properties of both objects.

    ```ts
    // Example:
    type merged = Merge<{a: number}, {b: string}> // {a: number, b: string}
    ```

- `PartialKeys` - Will receive an Object Type and a list of keys and return a new Object Type that includes all the properties of the original object, but with the specified keys set to optional.
  
    ```ts
    // Example:
    type partial = PartialKeys<{a: number, b: string}, 'a'> // {a?: number, b: string}
    ```

- `RequiredKeys` - Will receive an Object Type and a list of keys and return a new Object Type that includes all the properties of the original object, but with the specified keys set to required.

    ```ts
    // Example:
    type required = RequiredKeys<{a?: number, b: string}, 'a'> // {a: number, b: string}
    ```

- `ReadonlyKeys` - Will receive an Object Type and a list of keys and return a new Object Type that includes all the properties of the original object, but with the specified keys set to readonly.

    ```ts
    // Example:
    type readonly = ReadonlyKeys<{a: number, b: string}, 'a'> // {readonly a: number, b: string}
    ```

- `Modify` - Will Receive two Object Types and return a new Object Type that includes all the properties of the first and second objects, but with the properties of the second object overriding the properties of the first object (where applicable, like Object.assign).

    ```ts
    // Example:
    type modify = Modify<{a: number, b: string}, {b: number}> // {a: number, b: number}
    ```
