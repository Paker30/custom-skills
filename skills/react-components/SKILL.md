---
name: react-components
description: Use when writing or reviewing React components - prefer functional over class pattern.
---

# React components

Use this rules when writing or reviewing React code.

## 1. Use React function component over React class component

Components must be React functional component instead of React class component.

```jsx
// DO NOT DO: It's a class component
export class Message extends React.Component {
  render() {
    return <span>{this.props.message}</span>
  }
} 

// DO: It's a functional component
export const Message = ({ message }) => (<span>{message}</span>);
```

**When to apply**: Any time a new component is needed or a class component can be easily refactor to function component.

## 2. Children property

If there're properties that are declared only to be rendered (they looks like `children`) always declare them as `children` instead of adding a new parameter

```jsx
// BAD: It's a children because component does not handle it, it just renders it

export const Card = ({ title, message, body}) => (
  <article>
    <h1>{title.toUpperCase()}</h1>
    <section>
      <p>{message.toLowerCase()}</p>
    </section>
    {body}
  </article>
);

// GOOD: There's a children property which is React's standard property
export const Card = ({ title, message, children}) => (
  <article>
    <h1>{title.toUpperCase()}</h1>
    <section>
      <p>{message.toLowerCase()}</p>
    </section>
    {children}
  </article>
);
```
