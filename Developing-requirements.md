- Use 7.1 PHP syntax (parameter types, return types) in methods
- Models, Controllers, Services, Repositories names must be **singular**. **HCUser** not HCUsers
- Must use single quotation marks ' instead double " quotation marks in array parameters and etc. 
- Must use PSR2 coding standart for code, and PSR4 for class autoloading.
- Route must not have 'as', 'uses', 'prefix' etc.. Instead use functions 
`->name('routename')->middleware('auth')`
