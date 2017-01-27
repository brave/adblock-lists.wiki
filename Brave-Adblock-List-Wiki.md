# References
## Writing blocking rules: syntax reference
* _**Prefix**_ with `@@` for _**exceptions**_ 
* Use `||` for _**host anchored filters**_
* Use `@@||` to _**allow a list**_ with _**a host anchored filter**_
* _**Append**_ `$domain=domainname.com` to the end of a rule to apply that rule to a specific domain.
* Append `^$third-party` to rules that apply to third parties.
_example:_ `||thirdpartydomainexample.com^$third-party`
* Prefix notations with `!` within a line break between rules, to describe the purpose for the next rule in the list.
_example:_ `! This rule applies for this thing which deserves notation`

## Site blocking rules: examples
### Blocking rule that makes an _exception_ for a network request
This would be used to make an exception in order to get a piece of content to work. 
_Typically used a **last resort** option_ 
_example:_ `@@||tags.difficultvendorexample.com/folderexample/*/difficultfileexample.js$domain=difficultpubdomainexample.com`

### Blocking rule to block a network request
This would be used to block a network request in order to get a piece of content to work. 
_Typically used for sites that use an anti-ad blocker that would obstruct content when ad blocking is detected. _
_Example:_ 
`||antiadblockingresourcehostexample.com/antiadblockingfileexample.js$domain=publisherdomainexample.com`

### Blocking rule to globally block a third party
This would be used to block a third network request for an ad server, vendor, etc. 
_Example:_ 
`||thirdpartydomain.com^$third-party`