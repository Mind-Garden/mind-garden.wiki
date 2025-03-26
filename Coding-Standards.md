# Project Structure

All source code for the web application should be contained within the `src` directory. The `src` directory is broken into the following sub-directories:

* `actions` - Contains server action modules for performing server actions. This includes database procedures commonly used through the application.
* `app` - Contains code for each routed page in the application, as well as the API endpoints in `app/api`.
* `components` - Contains the React components used throughout the application. Is broken into sub-directories to better organize components based on what they are used for (feature, page, etc.)
* `lib` - Contains modules for common code used throughout the application. Utilities for dates, times, fonts, the email service, etc.
* `supabase` - Contains modules for connecting to, and interacting with the supabase database for the application.
* `tests` - Contains testing modules and documentation for acceptance, unit, integration, and load testing.

# Testing

This application uses Jest for completing unit and integration tests. Each test file follows a naming pattern of `*.spec.ts`. Where suites are grouped in `describe` blocks with each test residing in an `it` block. For load testing, the application uses `artillery` and `playwright` in tandem as our application uses NextJS server actions which require user interaction.

# Formatting and Syntax

* Use single quotes (`'`) unless absolutely necessary (json, classNames, etc.)
* Always use a semicolon (`;`)
* Use a tab width of 2
* All imports and objects should have a space in their brackets (i.e. `{ <object> }`)
* Wrap lines after column 80
* Ensure imports are alphabetically ordered
* Unused imports are not permitted
* All imports should use typescript aliasing (i.e. instead of `./src/*` use `@/`)

# Naming Conventions

* Variables are named using camel case (i.e. `myVariableName`)
* Files are named using kebab case (i.e. `my-file-name.ts`)
* Components are named using Pascal case (i.e. `MyComponentName`)

