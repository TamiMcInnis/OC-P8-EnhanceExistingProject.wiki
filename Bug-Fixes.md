There were two **bugs** in the provided code to find and correct. 

## Bug #1
The first bug was a simple spelling mistake in defining a method. The resulting error was that any place that this method called would return an undefined error, as the code was looking for the incorrect spelling as the name of the method. Note in the original code below, that the first method defined is `.adddItem` as opposed to `.addItem`.

This bug was found and corrected quite easily, so that now when the method is called it produces the results expected.

**Original code**

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/Bug1_originalCode.png" width="500">

**Updated code**

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/Bug1_updatedCode.png" width="500">

## Bug #2

The next bug was in a function that produced IDs for each to-do item in the list as they were created. These IDs are imperative for the app to be able to find existing to-do tasks whenever a user wishes to edit, check off or delete an existing item. The problem with the existing code was that it created IDs by random number generation, which could result in duplicate IDs.

This was corrected by replacing the random number generation with a simple global method to get a new instance of UTC time in milliseconds, which will never duplicate. It also lessened the code by 7 lines, and removed a lengthy `for()` loop.

**Original code**

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/Bug2_originalCode.png" width="500">

**Updated code**

<img src="https://github.com/TamiMcInnis/OC-P8-EnhanceExistingProject/blob/master/wiki_images/Bug2_updatedCode.png" width="500">
