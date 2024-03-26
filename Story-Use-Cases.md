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

## As a stay-at-home parent, I want to communicate and collaborate with other parents, so that I can find and build recipes that we all make for our kids.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User navigates to the communities section | System displays available communities, including ones the user has frequently accessed |
| User selects a community they are interested in | System displays all posts from that community, with the most latest on the top |
| User selects a post they are interested in | System displays the post, and the comments on the post |
| User comments in one of the discussion threads | System analyzes where the comment should be added, then displays the page with the new comment |
| User creates a new post | System prompts the user for a title and description for the post |
| User links recipes to the post | System validates the recipe link |
|  | System links the recipe to the post |
| User clicks the like/dislike icon on the post | System updates the counter for the like/dislike |
|  | System displays the like/dislike count of the post |

## As a stay-at-home parent, I want to be able to filter out recipes based on my kids allergies and dietary needs, so that I don’t need to look for alternatives to ingredients when cooking.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User adds allergies and dietary needs into their profile | System saves the dietary restrictions to user's data |
| User accesses the recipe search page | System displays the search page with options for parameters (ingredients, ethnic origin, etc.). |
|  | System prompts to ask if it should filter out recipes based on inputed dietary restrictions |
| User replies to the prompted message | System adds that as a search parameter |
| User inputs search criteria into the search bar and selects search parameters. | System validates the input and prepares to search. |
| User clicks the 'Search' button | "System queries the database with the provided criteria and parameters" |
|  | "System retrieves and displays a list of recipes matching the criteria." |
| User selects a recipe from the list | System displays the selected recipe with full details, including ingredients, preparation steps, and multimedia content if available |

## As a stay-at-home parent, I want to save mine and my kids’ favorite recipes, so that I don’t need to search it again each time.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User opens a recipe | System displays the recipe with full details, including ingredients, preparation steps, and multimedia content if available |
| User clicks on save button | System displays different lists user can save the recipe to, including an option to add a new list |
| User clicks on add new list | System prompts for a list name |
| User provides name for the new list | System creates a new list in the user's profile with the provided name |
|  | System adds the link to the recipe in the specified list |
| User navigates to their profile | System retrieves the user's profile data and displays it, including the list they have created |
| User clicks on the list they want to see | System displays links to recipes saved in that list |

## As a stay-at-home parent, I want to be able to find kid friendly recipes with simple to understand instructions, so that I can cook with my kids as well.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User accesses the recipe search page | System displays the search page with options for parameters (ingredients, ethnic origin, etc.). |
| User inputs search criteria into the search bar and selects search parameters. | System validates the input and prepares to search. |
| User clicks the 'Search' button | "System queries the database with the provided criteria and parameters" |
|  | "System retrieves and displays a list of recipes matching the criteria. If kid friendly option is selected, only recipes with simple ingredients and non-complicated recipes are shown" |
| User selects a recipe from the list | System displays the selected recipe with full details, including ingredients, preparation steps, and multimedia content if available |

## As a first-time cooker, I want to have access to helpful resources and guides on fundamental cooking techniques, so that I can build a strong foundation for future culinary endeavors

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User navigates to the platform's homepage. | Display "Cooking Basics" section. |
| Display "Cooking Basics" section. | List basic techniques with descriptions. |
| User selects a technique. | Show detailed instructions and tips. |
| User wants to save the technique. | Allow saving to profile or favorites. |
| User finishes learning. | Suggest related techniques or recipes. |
| User may explore more or navigate away. | Offer navigation options. |

## As a first-time cooker, I want to find simple recipes with clear and concise instructions, to so that I can follow them easily and successfully cook a meal without feeling overwhelmed.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User logs into the cooking platform. | Display search bar and recipe categories. |
| User enters "simple recipes" into the search bar. | Show list of simple recipes. |
| User selects a recipe from the list. | Present recipe details: ingredients, steps, and time. |
| User wants to understand the recipe better. | Provide tooltips or explanations. |
| User starts cooking. | Offer step-by-step cooking mode. |
| User completes cooking the meal. | Prompt user to rate the recipe and share on social media. |
| User wants to explore more. | Suggest related recipes or navigation options. |

## As a first-time cooker, I want to be able to search for recipes based on readily available ingredients in my pantry or grocery store, so that I can avoid unnecessary shopping trips and food waste.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User accesses the recipe search feature. | Display search bar and ingredient filters. |
| User enters available ingredients into the search bar. | Return a list of recipes that can be made with the entered ingredients. |
| User selects a recipe from the list. | Present recipe details, including required ingredients and cooking instructions. |
| User wants to substitute an ingredient. | Provide suggested substitutions or offer alternative recipes. |
| User decides to cook the selected recipe. | Offer option to add missing ingredients to a shopping list. |
| User finishes cooking. | Prompt user to rate the recipe and save it for future reference. |
| User wants to explore more recipes. | Suggest related recipes or offer browsing options based on ingredients. |

## As a first-time cooker, I want to be able to find recipes with reviews and ratings from other users, so that I can feel more confident about trying something new and gauge the success of the recipe before attempting it.

| User Action                                        | System Response                                                      |
|----------------------------------------------------|----------------------------------------------------------------------|
| User accesses the recipe search page | System displays the search page with options for parameters (ingredients, ethnic origin, etc.). |
| User inputs search criteria into the search bar and filters by rating | System validates the input and prepares to search. |
| User clicks the 'Search' button | "System queries the database with the provided criteria and parameters" |
|  | "System retrieves and displays a list of recipes matching the criteria. If kid friendly option is selected, only recipes with simple ingredients and non-complicated recipes are shown" |
| User selects a recipe from the list | System displays the selected recipe with full details, including ingredients, preparation steps, and multimedia content if available |
| User clicks Add review button | System prompts for rating and review |
| User rates the recipe and adds their review | System uses the provided rating to calculate a new rating for the recipe |
|  | System verifies the review comment is not null, and adds it to the list of reviews for the recipe |

## As a first-time cooker, I want to see helpful tips from other first-time cookers such as substitutions for hard-to-find ingredients, so that I can feel more confident in experimentation in the kitchen.

| User Action | System Response |
| --- | --- |
| User accesses the cooking tips section on the website. | System displays the cooking tips section, highlighting tips specifically from other first-time cookers. |
| User searches for tips on ingredient substitutions. | System validates the input and prepares to search for tips related to ingredient substitutions. |
| User clicks the 'Search Tips' button. | System queries the database for cooking tips related to ingredient substitutions from other first-time cookers. |
| | System retrieves and displays a list of helpful tips, including ingredient substitutions. |
| User selects a tip that matches their current cooking needs. | System displays the full details of the selected tip, including the substitute ingredient, quantity needed, and any adjustments to the cooking process. |
| User applies the tip to their cooking process. | System remains idle, providing an option for the user to contribute their own tip after cooking. |

## As a first-time cooker, I want to see a glossary of basic cooking terms, so that I don’t get confused by unfamiliar words in recipes.
| User Action | System Response |
| --- | --- |
| User accesses the glossary section on the website. | System displays the glossary section with a focus on basic cooking terms. |
| User browses through the glossary alphabetically or uses a search function. | System provides an alphabetical list and a search bar for finding specific cooking terms. |
| User inputs a specific term into the search bar. | System validates the input and displays the definition of the cooking term. |
| User selects a term from the alphabetical list. | System displays the definition, usage, and possibly a video or picture to illustrate the term. |
| User interacts with the term definition for further information. | System provides additional resources or recipes related to the term to deepen the user's understanding. |
