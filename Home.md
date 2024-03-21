Welcome to the Rent-A-Mate wiki!

Team: 
- Samuel Garcia Correa
- Juan Alejandro Osorno Bustamante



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



