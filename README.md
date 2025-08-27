1. ALPHABET SOUP
   
   The goal was to rearrange the letters of a given word into alphabetical order.
   
   I realized that Python already provides a built-in function sorted() which can take a string and return the letters sorted.

   Since sorted() returns a list, I had to join it back into a single string using "".join().

   I wrapped this into a function called alphabet_soup to make it reusable.

   Finally, I tested the function with sample words like "hello" and "hacker".

   2. EMOTICONS

      The task was to replace specific words in a sentence with corresponding emoticons.

      I created a dictionary replace that stores key-value pairs where the key is the word (like "smile") and the value is the emoticon (like ":)").

      To perform the replacement, I looped over the dictionary items and used the replace() method to swap each word with its matching emoticon.

      I put this logic inside a function emotify so I could call it with different sentences.

      Then I tested it with several sentences to check if the replacements worked correctly ("You make me smile" → "You make me :)").

   3. UNPACKING LIST

      Here the goal was to break a list into three parts: the first element, the middle elements, and the last element.

      I recalled Python’s unpacking feature, which allows assigning multiple variables in one line.

      By writing first, *middle, last = pack, I was able to capture the first value in first, the last value in last, and everything in between in middle.

      I printed each part separately to confirm the result.
