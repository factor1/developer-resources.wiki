We write code in a consistent style that emphasizes cleanliness and team communication.

Some of our high level guidelines:
- Be consistent.
- Don't violate a guideline without a good reason. (A reason is good when you can convince a teammate)
- Avoid inline comments when possible 
- Break long lines after 80 characters
- Delete trailing whitespace
- Don't miszpell 
- If you break up a hash, keep the elements on their own lines and closing curly brace on its own line
- A tab indent should be set to **two spaces**
- Indent continued lines one tab
- Use an empty line between methods
- Use empty lines around multi-line blocks
- Use spaces around operators, except for unary operators, such as `!`
- Use spaces after commas, after colons and semicolons, around `{` and before `}`

## Table Of Contents 
- [Naming Conventions](https://github.com/factor1/developer-resources/wiki/Code-Standards#naming-conventions)
- [HTML](https://github.com/factor1/developer-resources/wiki/Code-Standards#html-code-standards)

## Naming Conventions 
- As of April 2017 we are working towards all projects using [BEM](http://getbem.com/naming/) naming conventions for HTML/CSS
- Avoid abbreviations
- Avoid object types in names (`user_array`, `email_method CalculatorClass`, `ReportModule`)
- Name variables, methods, and classes to reveal intent
- Treat acronyms as words in names (XmlHttpRequest not XMLHTTPRequest), even if the acronym is the entire name (class Html not class HTML)

## HTML Code Standards
- Always use Semantic Markup
- Approach the document with practicality over purity
- Prefer double quotes for attributes.
- Consistency and conventions between team members is paramount.
- Solutions should be as simple and clear as possible.
- Solutions should serve a specific purpose.
- Clever code does not mean good code; readability is critical
- Nested lists MUST NOT be more than 3 levels deep
- HTML attributes should come in this particular order for easier reading of code.

1. id, name
1. class
1. src, for, type, href, value
1. data-*
1. title, alt
1. role, aria-*