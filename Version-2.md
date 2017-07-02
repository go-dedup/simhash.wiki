Having forked from [mfonda/simhash](https://github.com/mfonda/simhash), `go-dedup/simhash` has been through a serious of interface changes, and is now stabilized and would soon be released as version 2. 

## Version 1

For the old [mfonda/simhash](https://github.com/mfonda/simhash) interface, please use 

`import "gopkg.in/go-dedup/simhash.v1"`

instead. 

Check out http://gopkg.in/go-dedup/simhash.v1 for rest of the details. E.g., the source code for version 1: is available at https://github.com/go-dedup/simhash/tree/v1.0, etc. 

### Version 1 Diagram 

Here is the type & function-dependency diagram for version 1:

![v1](http://img.vim-cn.com/72/d451c90ea626ce8e7b7c31c2af2d62c810ae9d.png)

The key characteristic of version 1 is that most functions are provided as package functions. 

## Version 2

Version 2 heavily use the Go's interface, to make it easy to extend `simhash` across different languages, because when talking about similarity checking, the written language being checking is another import aspect and cannot be avoided. 

The goal of version 2 is to have different languages have a very similar user interface (API). As a comparison, in version 1, to get a simhash for plain English, you do

`hash = simhash.Simhash(simhash.NewWordFeatureSet(d))`

However, to get a simhash for UTF strings, you do

`hash = simhash.Simhash(simhash.NewUnicodeWordFeatureSet(d, norm.NFC))`

It get the job done, but not perfect. 

This is what version 2 is addressing. 

### Version 2 Diagram 

Here is the type & function-dependency diagram for version 2:

![v2](http://img.vim-cn.com/ce/a3d4d858c7c3d2cb6eb5a6cd72f17defa39dc2.png)

The key characteristic of version 2 is that 

- most of `simhash` related functions are provided as method(/member) functions of `SimhashBase` type(/class). 
- and also very importantly, the `UnicodeWordFeatureSet` related functions no longer exist in above diagram. 

Now, where are the `UnicodeWordFeatureSet` related functions? They have been refactored into a different package:

![v2utf](http://img.vim-cn.com/c7/e3b1416f9c2eea763e884fac9d590886277e24.png)

So what's the advantages of such maneuver? 

### Version 2 Unified Interface 



