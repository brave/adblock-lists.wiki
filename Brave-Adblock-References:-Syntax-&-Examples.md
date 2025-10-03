# References

Below is a summary of the most important rules. See the [uBlock Origin static filter syntax page](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax) for more information on this syntax and [this support page](https://support.brave.app/hc/en-us/articles/6449369961741-How-do-I-manage-adblock-filters-in-Brave) for what is supported in Brave.

## Writing blocking rules: syntax reference
* _**Prefix**_ with `@@` for _**exceptions**_ 
* Use `||` for _**host anchored filters**_
* Use `@@||` to _**allow a list**_ with _**a host anchored filter**_
* Add `$important` to overrule any exception
* Add `$badfilter` to except a specific rule
* _**Append**_ `$domain=domainname.com` to the end of a rule to apply that rule to a specific domain.
* Append `^$third-party` to rules that apply to third parties.
_example:_ `||thirdpartydomainexample.com^$third-party`
* Prefix notations with `!` within a line break between rules, to describe the purpose for the next rule in the list.
_example:_ `! This rule applies for this thing which deserves notation`

## Site blocking rules: examples
### Blocking rule that makes an _exception_ for a network request
This would be used to make an exception in order to get a piece of content to work. 
Typically used a **last resort** option 
_example:_ `@@||tags.difficultvendorexample.com/folderexample/*/difficultfileexample.js$domain=difficultpubdomainexample.com`

### Blocking rule to _block_ a network request
This would be used to block a network request in order to get a piece of content to work. 
Typically used for sites that use an anti-ad blocker that would obstruct content when ad blocking is detected.
_example:_ 
`||antiadblockingresourcehostexample.com/antiadblockingfileexample.js$domain=publisherdomainexample.com`

### Blocking rule to _globally block a third party_
This would be used to block a third network request for an ad server, vendor, etc. 
_Example:_ 
`||thirdpartydomain.com^$third-party`

### Wanting to avoid a block. Which overrules a specific block on the url. Removes the rule from being applied.
_Example:_ 
`||thirdpartydomain.com^$third-party,badfilter`

### To force a block no matter the exceptions (may cause breakages on those sites needing the exceptions)
_Example:_ 
`||thirdpartydomain.com^$third-party,important`