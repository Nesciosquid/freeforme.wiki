## 1. Load and Process CSV

1. Use drag-and-drop handlers to load a CSV file.
1. Parse it using PapaParse.
1. Save the first row as 'headers', which will be used as keys later.
   * Headers are processed to make sure no two are the same. If two match, a number is added to the second one.
1. Process all other rows as SurveyResponses, which contain answers indexed by the headers.

## 2. Collate responses

1. Iterate through all SurveyResponses, creating a ResponseType for each unique string response.
   * Responses are separated by header, so that they don't conflict if two different columns contain similar responses.
1. ResponseTypes track the number of SurveyResponses that match them.

## 3. Create divs

1. Create a separate header div for each header.
1. Create an 'uncategorized' ResponseCategory, which will initially hold all ResponseTypes, and create a div for it as well.
   * Add a draggable card for each ResponseType to this initial category. 
1. Create a 'New Category' ResponseCategory, which holds nothing, and create a div for it as well.

## 4. Set up drag handlers

1. Set up a separate Dragula drake for each header div, so that you can't drag responses from one survey question into the categories for a different question.
1. When a response card is dragged onto a "New Category" div, make a new ResponseCategory with that card's name as the category name, then update the "New Category" div to represent that category instead.
   * Afterwards, create another empty "New Category" ResponseCategory and div.
1. When a response card is dragged onto a non-blank category div, transfer the corresponding ResponseType to that ResponseCategory and update the counts on the new and old categories.
1. When a response card is dragged away from a category div, leaving it empty, remove that div from the display. 


 