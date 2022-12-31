# How to contribute
Follow the steps below to start contributing.
## IDE
You will need an IDE to help contribute to the gacha bot, I recommend Visual Studio Code as it is very lightweight, easily installed and offers great extensions.

## Git
If you have never used git before, check out [this guide](https://github.com/git-guides). If command line inherently scares you, additional tools such as [GitHub desktop](https://desktop.github.com/) and [Github Extension for VisualStudio](https://marketplace.visualstudio.com/items?itemName=GitHub.GitHubExtensionforVisualStudio) can provide most of the functionality you need in a user friendly interface.

## Contribution workflow
1. Fork the repository, then clone the fork onto your pc
2. Make your changes and TEST them
3. Push the changes
4. Create a pull request for the master branch

# Contribution guidelines
Before creating a pull request, please ensure your commit meets all the below requirements. Thank you in advance.

## Your code uses tab indention of size 4
In this project, I use tab indention of size 4 (spaces). Please abide this rule.
```py
❌ for i in range(10):
     print(i)
✔️ for i in range(10):
       print(i)
```
If your editor defaults to a different lenght, look up how to change it.

## Your code conforms to modern PEP8 naming conventions
Stick to the current style; don't use camelCase, use strict typehinting (use a linter such as pylint or mypy) and
always add a docstring (and comments for longer methods) no matter how obvious the purpose may seem. Additionally, a general good practice which many people seem to miss is trying to be a never nester, handle special cases first or split things up into different methods.
Please be mindful of past developers and don't reformat code/change styles just for the sake of it.

Examples:
```py

# function naming and type hinting
❌ def addNumbersTogether(*nums): ...
✔️ def add_numbers_together(*nums: int) -> int: ...

# boolean expressions
❌ if a == True or b != True: ...
✔️ if a or not b: ...

# never nesting, note that depending on the amount of code case 1 
# can be valid.
❌ for fruit in fruits:
       if fruit == "apple":
           ...
✔️ for fruit in fruits:
       if not fruit == "apple":
           continue
       ...

# writing meaningful docstrings
❌ def count_item(self, item: Item) -> int:
✔️ def count_item(self, item: Item) -> int:
       """Returns the amount of stacks of the given item located within
       the inventory."""
```


## Your code abides the design pattern
I chose to go with an object oriented design of the gacha bot because I think it applies very well. Please avoid writing functional modules, of course it is fine to write helper functions outside the class, but if you're only going to need that helper function once define it inside the method that needs it instead. On the other hand, try not to increase the inheritance cohesion.

