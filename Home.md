Welcome to the Rent-A-Mate wiki!

Team: 
- Samuel Garcia Correa
- Juan Alejandro Osorno Bustamante

Programming Style guide:
In the proyect we use the programming style clean code, this type of coding allow us to a have a clean code that is easy to read, maintain, extend, and change by any developer in the time.
The guide  we have chosen is used this way in our project:

1. Naming Conventions:
	- Use descriptive names for variables, functions, classes, and methods.
	- Follow the camelCase convention for naming variables and functions.
	- Use PascalCase for naming classes and methods.
	- Avoid single-letter variable names except for simple loop counters.

2. Indentation and Formatting:
	- Use 4 spaces for indentation.
	- Limit lines to 79 characters to ensure readability.
	- Use blank lines to separate logical sections of code.
	- Use consistent formatting throughout the codebase.

3. Comments:
	- Write clear and concise comments to explain complex logic or algorithms.
	- Use inline comments sparingly and only when necessary to clarify code.
	- Update comments when making changes to code to keep them relevant.

4. Function and Method Length:
	- Keep functions and methods short and focused on a single task.
	- Aim for functions and methods that are no longer than 20 lines.
	- Break down complex functions into smaller, more manageable ones.

5. Error Handling:
	- Implement appropriate error handling to handle exceptions gracefully.
	- Use try-except blocks for handling exceptions where necessary.
	- Provide informative error messages to aid in debugging.

6. Code Readability:
	- Write code that is easy to understand and maintain.
	- Use meaningful variable names that convey their purpose.
	- Avoid overly complex expressions or nested logic.
	- Use whitespace and formatting to improve readability.

7. Consistency:
	- Follow established conventions and patterns within the project.
	- Maintain consistent coding style, naming conventions, and formatting.
	- Refactor code to adhere to established standards when necessary.

Programming Rules:

Controllers:
	- Each route should be associated with a corresponding view function.
	- Use meaningful names for URL patterns to improve readability.

Models:
	- Follow Django's naming conventions for model classes and fields.
	- Use verbose names for model fields to provide clarity.
	- Include relevant comments in models to explain complex relationships or constraints.

Views:
	- Ensure that each view function performs a specific action or serves a particular purpose.
	- Keep view functions lightweight by delegating business logic to model methods or separate utility functions.
	- Avoid business logic in views, and instead, delegate it to the appropriate model or service layer.

Templates:
	- Ensure that all templates are written in HTML format.
	- Use template inheritance to promote code reusability and maintainability.
	- Include only presentation logic in templates, and avoid including business logic.

Routing:
	- Define URL patterns in the project's URL configuration file (urls.py) and include them in the main urlpatterns list.
	- Use named URL patterns to facilitate reverse URL resolution and improve maintainability.
	- Organize URL patterns logically, grouping related routes together for clarity and ease of navigation.



