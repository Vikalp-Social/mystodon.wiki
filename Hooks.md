# useLocalStorage

It is a custom hook created to allow persistence of data stored in a React State on refresh. It utilizes the browser's local storage to achieve persistence.

It takes 2 parameters as input - `key` and `value`. If the given key does not have a value stored, then the input value is assigned to it. If there is a value, it is returned. The `setValue` function is used to set the value in the React State

```
const [value, setValue] = useState(() => {
    try {
      const localValue = window.localStorage.getItem(key);
      return localValue ? JSON.parse(localValue) : initialValue;
    } catch (err) {
      console.log(err)
      return initialValue;
    }
  }) 
```

A `useEffect()` is present to actively update the value for a given key upon any changes.

```
useEffect(() => {
    window.localStorage.setItem(key, JSON.stringify(value))
  }, [key, value])
```

Finally, the `value` and the `setValue` function are returned. This custom hook works similar to a React State Hook.