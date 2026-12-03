---
name: code-review
description: Use it when reviewing TypeScript, JavaScript or CSS code.
---

# Code Review tips Preferences

Use this rules when reviewing TypeScript or JavaScript code.

## Death code

Search for code which has become "death code", in many cases we forget to remove code which has become "death" after updating the code base.

```ts
const isActive = true;

if (isActive) {
  console.log('flag is active')
}
else {  //else clause is death code
  console.warn('flag is not active');
}
```
