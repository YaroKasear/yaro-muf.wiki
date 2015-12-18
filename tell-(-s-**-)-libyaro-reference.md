s - Content to tell the user.  

Displays the string s to the user running the program (me @). This is similar to the common .tell macro, though it has a key couple of differences:

* It processes some [[special tags|lib-yaro-tags]] lib-yaro introduces to respect a user's preferences.
* While it supports Neon-style tags, which the special lib-yaro tags take the form of, it also enables emoticons such as ^_^ to go through without escaping. The downside is that this means any special custom tags set on ProtoMUCK itself no longer work. As this is a rarely used feature in the first place I don't feel this is a big loss.

Example:

`"^SUCCESS_COLOR^Hello, world!" tell`

This will cause lib-yaro to look up your SUCCESS_COLOR setting according to the [[configuration framework's|lib-yaro-config]] rules.