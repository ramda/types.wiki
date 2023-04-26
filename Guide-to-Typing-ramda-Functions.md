**DRAFT**

Just getting some notes in here, will come back and do this properly in a few days

When passing an overloaded function into another function, typescript takes the **last** definition (see [here](https://www.typescriptlang.org/docs/handbook/2/conditional-types.html)). This means the most common definition should come last, eg

```typescript
export function filter<T, P extends T>(pred: (val: T) => boolean): {
  (dict: Record<string, T>): Record<string, P>
  (list: readonly T[]): P[];
};

// if `(dict: Record<string, T>): Record<string, P>` was last,
// then `filter` would be expecting `Record<string, T>` as the argument and this function would fail
const pickFooAndFilter = pipe(prop('foo'), filter(isNotNil));
```

When an argument is just `<T>`, the `__: Placeholder` variation must come first, but `Placeholder extends any`

```typescript
// this one doesn't come first
export function assoc<K extends keyof U, U>(prop: K, __: Placeholder, obj: U): { /* ... */ }
export function assoc<T, K extends keyof U, U>(prop: K, val: T, obj: U): { /* ... */ }

// then this
const setFoo = assoc('foo', __, obj);
// would try to `obj['foo'] = __` instead of returning `(val: T) => O`
```