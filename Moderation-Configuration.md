# Moderation Configuration
This step will change in future versions, but right now categories to exclude from moderation are hard coded into the code to ignore violence and sexual requests. If you would like to allow any other categories or remove these exclusions you need to update a certain part of the Execute C# Action in the GPT custom action. Edit the code and update this line:

            // Specify the excluded categories for moderation
            string[] excludedCategories =
            {
                "sexual",
                "violence"
            }; // Add the categories you want to exclude
            
The full list of moderation categories available can be found at:
https://platform.openai.com/docs/guides/moderation

Make sure that each category in the list ends with a comma except for the last entry when adding additional categories or removing any.