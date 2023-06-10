
# 10th June 2023

## Tennis Refactoring, Java and JUnit

🍅

What we learned:
We wanted to know how to use find and replace to improve field names in one of the classes. We wanted a regex to pick out the original names and asked ChatGPT:

> Write a regular expression that matches the substring "p2" in "p2;" and "p2)" but not in "p2N"

ChatGPT answered with the regex

`p2(?![N])` (`p2(?!N)` also works and is simpler?)

And the explanation:
- p2 matches the characters "p2" literally.
- (?!...) is a negative lookahead assertion. It ensures that the following character is not "N".
- [N] matches the character "N" literally.

How we felt:
Andrzej: I found it hard to understand how the tests worked or where to start until we got started by finding the shortest implementation and began improving names. I think the 5-minute switching and **strict** time limit worked well. I would like to continue with this format. We both need to do short, focused kata regularly. Ideally in pairs.