# User Stories and System Responses

## As a food enthusiast, I want to browse recipes based on different parameters like ingredients or ethnic origin, so that I can explore a wide variety of foods that I might not otherwise have encountered.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User accesses the recipe search page.              | System displays the search page with options for parameters (ingredients, ethnic origin, etc.). |
| User inputs search criteria into the search bar and selects search parameters. | System validates the input and prepares to search.                   |
| User clicks the 'Search' button.                   | System queries the database with the provided criteria and parameters. |
|                                                    | System retrieves and displays a list of recipes matching the criteria. |
| User selects a recipe from the list.               | System displays the selected recipe with full details, including ingredients, preparation steps, and multimedia content if available. |

## As a food enthusiast, I want to include a picture of the dish or embedded video of the dish I am sharing a recipe on, so that I can communicate what the dish should look like and draw others to being interested in it.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User navigates to the 'Share Recipe' page.         | System displays the recipe submission form, including fields for title, ingredients, instructions, and multimedia upload (photos/videos). |
| User fills out the recipe details and selects the 'Add Photo/Video' option. | System prompts the user to upload a file or provide a video link.    |
| User uploads a photo or video file from their device or pastes a video link and submits the recipe. | System validates the file type and size or verifies the video link, then processes the upload. |
|                                                    | System displays a preview of the uploaded multimedia content to the user for confirmation. |
| User confirms the submission.                      | System adds the recipe with the included photo or video to the database and publishes it on the platform. |
|                                                    | System notifies the user that the recipe has been successfully shared and is now visible to other users. |

## As a food enthusiast, I want to see related dishes when viewing a recipe, so that I can more easily prepare larger meals for celebrations or gatherings.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User selects and views a recipe they are interested in. | System displays the recipe details, including ingredients, preparation steps, and multimedia content if available. |
|                                                    | System analyzes the current recipe's ingredients, cuisine type, and other metadata to find and suggest related dishes. |
| System displays a section titled "Related Dishes" below the recipe or on the sidebar. | The related dishes section shows a list of recipes that complement the current one, including thumbnails and brief descriptions. |
| User clicks on a related dish that interests them. | System navigates the user to the detailed page of the selected related dish. |
