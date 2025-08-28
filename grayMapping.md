Modulate bit sequences to constellation symbol sequences (w/ Gray mapping)

### Function Call

```
function const = grayMapping(M,constType)
```

### Summary

    Gray Mapping for digital modulations.
    
    Parameters
    ----------
    M : int
        modulation order
    constType : 'qam', 'psk', 'pam' or 'ook'.
        type of constellation.
    
    Returns
    -------
    const : np.array
        constellation symbols (sorted according their corresponding
        Gray bit sequence as integer decimal).

- ook

- qam
- pam
- psk

