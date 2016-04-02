Welcome to the LibraryManager wiki!
######Welcome to the sportscafe-android wiki!

#### Java Code Style 

- Overloads : never split 

- Braces : Use even if empty body / one line 
   *  If empty body braces together in same line : {} 
   *  One Statement Per line

- Arrays : The square brackets form a part of the type, not the variable: String[] args, not String args[].

- Class names are written in UpperCamelCase.

- Method names are written in lowerCamelCase.

- Variable names are written in lowerCamelcase.

- Methods are named according to the action(verb) they do.

- Constant names use CONSTANT_CASE: all uppercase letters, with words separated by underscores. 

- Boolean variables should contain isPrefix.

- Resource all strings constants in string.xml, colors constants in colors.xml and array constants in arrays.xml


Ref : https://google.github.io/styleguide/javaguide.html


#### Android Code Style 

- Every string should be inside string.xml.

- Id's of every UI element should be the first attribute.

- Color , styles and other values should be inside respective values xml files.

- Android support version should be v7 except v4 for swipe and refresh.

- Always clean project while pushing it to github.

- Put passwords and sensitive data in gradle.properties(if any)

- Use Fragments to represent a UI screen

- Use Activities just to manage Fragments

- Layout XMLs are code, organize them well

- Use styles to avoid duplicate attributes in layout XMLs

- Use multiple style files to avoid a single huge one

- Keep your colors.xml short and DRY, just define the palette

- Also keep dimens.xml DRY, define generic constants

- Do not make a deep hierarchy of ViewGroups

- Avoid client-side processing for WebViews, and beware of leaks

- Use SharedPreferences for simple persistence, otherwise ContentProviders

- Look this for more guidelines :http://developer.android.com/training/best-performance.html
