---
name: code-review
description: Use it when you need to review code that involves TypeScript, JavaScript, CSS or React code.
---

# Code Review tips Preferences

On a code review check the code against this list before finalizing the review. It is a topics I want to pay attention on while code is reviewed.

## Code duplicity

Pay attention (and point out) to code which looks different on the surface but in truth are the same for example:

```javascript
const add = (a, b) => a + b;

// This function is same as add even though its nama and parameters are different
const increasePrice = (original, percentageIncrease) => original + original*percentageIncrease;
```

### Types duplicity

On TypeScript code pay attention (and point out) those types (types, interfaces, enums, classes...) which looks different on the surface but are the same for example:

```typescript
interface address {
    street: string;
    zipCode: number;
    city: string;
    country: string;
}

// customer has a copy of address inside, there're different options to shape customer without repeating code and using address
interface customer {
    name: string;
    surname: string;
    birthday: Date;
    street: string;
    zipCode: number;
    city: string;
    country: string;
}
```

## Death code

Search for code which has become "death code", in many cases we forget to remove code which has become "death" after updating the code base.
