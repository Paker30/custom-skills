---
name: typescript-tips
description: Use when writing or reviewing TypeScript - prefer ES2025/ES2026 APIs (Iterator helpers, Set methods, Temporal, using, Promise.try, Error.isError, Math.sumPrecise, Map.getOrInsert) over older patterns.
---

# TS Tips

List of conventions and patterns to follow when writing or reviewing TypeScript code.

## Descriptive Naming

- Use clear and descriptive names for variables, functions, and classes to enhance code readability.
- Avoid as much as it can one variable names unless it is a very small scope variable (like a for loop index).

```ts
//DO NOT

const { items, selectedItemIndexes } = proposition;
return selectedItemIndexes.map(i => items[i].id);

//DO
const { items, selectedItemIndexes } = proposition;
return selectedItemIndexes.map(index => items[index].id);
```

## Import by name

Always try to import from module by name rather than default

```ts
//DO NOT
import * as utils from './utils';

console.log(utils.formatName('Henry III'));

//DO
import { formatName } from 'utils';
console.log(formatName('Henry III'));
```

## Destructuring

- Use destructuring assignment to extract values from objects, exception can be when there would be name conflicts.

```ts
//DO NOT
(protocol) => {
    console.log(protocol.name);
    console.log(protocol.id);
}

//DO
({ name, id }) => {
    console.log(name);
    console.log(id);
}
```

- Use destructuring assignment to extract values from arrays.

```ts
//DO NOT
const numbers = [10, 20, 30, 40, 50];
const first = numbers[0];
const second = numbers[1];
const rest = numbers.slice(2);

//DO
[first, second, ...rest] = [10, 20, 30, 40, 50];
```

## Promises

- Use `async/await` syntax for handling asynchronous operations instead of traditional promise chaining with `.then()` and `.catch()`.

```ts
//DO NOT
fetchFromAPI()
  .then((records) => {
    const prettifyRecords = records.map(record => prettify(record));
    return prettifyRecords;
  });

//DO
const record = await fetchFromAPI();
const prettifyRecords = records.map(record => prettify(record));
return prettifyRecords;
```

- use `.then()` and `.catch()` to pipe multiple promises together (first promise should be in `async/await` syntax)

```ts
//DO NOT
const id = await fetchID();
const records = await fetchRecords(id);

//DO
const records = await fetchID().then((id) => fetchRecords(id));
```

- Use `promise.all` (check other methods like `Promise.allSettled` or `Promise.any` which might suit for different scenarios) when there are multiple promises that can be executed in parallel

```ts
//DO NOT
const protocols = await fetchProtocols();
const doctor = await fetchDoctor();

return [protocols, doctor];

//DO
return Promise.all([
    fetchProtocols(),
    fetchDoctor()
]);
```

## Loops

- Use `map`, `filter` or `reduce` when ever is possible over other ways of iterating

```ts
//DO NOT
const numbers = [10, 20, 30, 40, 50];
for(let i = 0; i < numbers.length; i++){
    console.log(numbers[i]);
}

//DO
numbers.map((number) => console.log(number));
```

## Functions

- Use arrow functions unless you need to use `this` context.

```ts
//DO NOT
function isSameProtocol(protocolA, protocolB) {
    return protocolA.id === protocolB.id;
}

//DO
const isSameProtocol = (protocolA, protocolB) => protocolA.id === protocolB.id;
```

- Create pure unary functions that take a single argument (in cases in which there would be many parameters which are related, group them into one object to have a unary function) and return a value without side effects, whenever possible.

- Compose functions to create more complex operations from simpler ones, promoting code reusability and maintainability.
- Curry functions when it makes sense to do so, especially for higher order functions or when creating utility functions.

## Types

### DRY types

- Avoid creating same types over and over under different names

```ts
// DO NOT
interface address {
    street: string;
    zipCode: number;
    city: string;
    country: string;
}

interface customer {
    name: string;
    surname: string;
    birthday: Date;
    street: string;
    zipCode: number;
    city: string;
    country: string;
}

// DO
interface address {
    street: string;
    zipCode: number;
    city: string;
    country: string;
}

interface customer extends address {
    name: string;
    surname: string;
    birthday: Date;
}
```
