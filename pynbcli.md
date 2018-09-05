# pynbcli

pynbcli is a CLI processor for [pynb](https://github.com/minodes/pynb) notebooks. 

Features

* no ipython dependencies
* less manual effort enabling pynb code to consume CLI parameters

## Usage

```
pynbcli ... 
```

## Situation 

parameter variables

## Technical Implementation

pynbcli utilizes dynamic code generation. Basically, the `def cells()` function from pynb is embedded into an class with some additional methods to hand over CLI parameters. pynbcli's main action is to augment `def cells()` at the beginning with an inner function definition, `set_cli_params()`, which re-assigns parameter variables when called. The developer has to include the call to `set_cli_params()` at an appropriate place within `def cells()`, therewith overwriting parameter variables with values fueled from the CLI. Regardless, whether the parameter values was previously set or even existed before, `set_cli_params()` will assign the CLI parameter value, effectively define a new variable.

```python
class PYNBCLI # added by pynbcli codegen

    # added by pynbcli codegen
    def __init__(self, param_var = 100):
        self.param_var = param_var
    # /added 

    def cells(self):

        # added by pynbcli codegen
        param_var = None
        def set_cli_params():
            nonlocal param_var
            param_var = self.param_var
        # /added

        # original content: parameter values from notebook
        param_var = value
        ...

        # added manually by developer
        set_cli_params()

        # other original content from notebook
        ...
```

The following figure depicts the on-the-fly code generation.

_TBD._

## Better integration with current pynb

pynb shall be able to use [cell tags similar to papermill](papermill#light-and-shadow). Evaluating cell tags code injection for the `set_cli_params()` call could be done at the right place. However, I do understand that pynb developer want to leave the source code as unchanged as possible. 

## Previous Approaches

I think, it is relevant to outline my previous approaches. It makes clear how I came up with the current solution. 
At the beginning, I wanted to keep the `def cells()` function unmodified. Nevertheless, it ended in dynamic code generation. 

### Global variables

**Idea:** declare variables derived from CLI params as global variables in some part of the software which runs before `def cells()`. so that a single function call can reassign 

**Problem:** The parameter variables in `def cells()` are always in local scope, even if there is a previous global declaration in another previously executed function. The re-declaration of variables' scope not possible.

Making the parameter variables global meant to add `global` keyword to all of them. Still, the approach requires a hook to change the variables after their first assignment in `def cells()`. Generally, global variables should be avoided.

### Macros and Inline code

This approach was developed partially in parallel to the previous one. 

**Idea:** Macros and/or inline code are instruments realizing code injection. 

**Problem:** Macros and inline code is exotic in python. There are a few approaches, for instance, inliner module ([blog](https://tomforb.es/automatically-inline-python-function-calls/), [github](https://github.com/orf/inliner)) by Tom Forbes inlines function calls, or [macropy](https://github.com/lihaoyi/macropy). However, it simply does not work for my use case. 

### Decorators

I learned a lot about decorators and realized that the variables can be decorated, too. This is often used in pythonic OO programming where instance variables are accessed using properties realizing an elegant getter/setter style. 

**Idea:** pack `def cells()` in an class, define all CLI variables as properties. When accessed from within `def cells()` the property decorator sets the variable _at the very first access_ with the value from the CLI. All following assignments behavior regularly.

**Problem:** Scoping. The variables in `def cells()` are in the local scope of the function, while the decorated variables of the object have a different scope. To make this work, I have to replace each parameter variable `var` by `self.var`.

**Learning:**
I still do not fully understand decorators in all their details. Mostly, due to some syntax I am not used to. I am impressed what people come with using this powerful instrument. However, having seen so many examples on stackoverflow in various contexts, I can meanwhile follow the code and understand how it works. It makes me confident to decide whether a proposed decorator fits my needs or whether I am able to adapt it, even if I don not understand every single line. 

### Update `locals()`

Close to code generation 

### Bytecode Hacking

The compiled python code is modified on the fly. Vijay provides a good introduction in his [blog](http://www.bravegnu.org/blog/python-byte-code-hacks.html). Artem Golubin illustrates another [quick start](https://rushter.com/blog/python-bytecode-patch/). Here is the idea. (Note: I have not tried bytecode hacking.)

**Idea:** Either add the function call for setting the parameter variables to CLI values at the appropriate position, or alternatively, modify the existing setting of parameter.

**Problem:** In either way, it is difficult to find the right spot to take action. It cannot be said that the fix always happen at the same place in the bytecode. The existing variable assignment may require an earlier or later fix. Having the developer to include the hook explicitly, gives him more control when to change the parameters. 