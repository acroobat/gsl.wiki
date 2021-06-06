
**Postprocessor** :
* base.c for libs, main.c for executable
* variables - only small letters
* `#define _gs_ok 0`
* brackets - template
* tabs
* `goto` - only for crypting(openssl)
* `typedef` - only capital letters
* `struct`, `enum` - ethics
* internal functions - starts with small letter, no underspaces.
* memory management - has to be in base.c even for bad libraries
* `;malloc(sizeof(struct student)); malloc(sizeof(struct student));` - memory management
* `#line` - only for base.c 
* programming style - bothside(protocol) only for plugins, hierarchy(library)
 


**Gsl:**

Compile: `premake5 gmake && make`

**Plugin:**

Compile: `cd plug && premake5 gmake && make`




