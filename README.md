 Objective

The goal of this task is to build a simple rule-based chatbot using Python. The chatbot interacts with users by responding to predefined inputs such as greetings and common phrases.

 Approach

The chatbot was implemented using the following concepts:

Functions: A function `chatbot()` is used to organize the chatbot logic.
  Loops: A `while True` loop keeps the chatbot running continuously until the user exits.
  Conditional Statements (if-elif-else): Used to match user inputs with predefined responses.
  Input/Output: The `input()` function takes user messages, and `print()` displays chatbot responses.

 Logic Flow:

1. The chatbot greets the user.
2. It waits for user input.
3. It checks the input against predefined conditions:

    "hello" → "Hi!"
    "how are you" → "I'm fine, thanks!"
    "bye" → exits the chatbot
4. If the input doesn't match, a default response is shown.

 Results

 The chatbot successfully responds to basic user inputs.
 It runs continuously until the user types "bye".
 It handles unknown inputs gracefully with a fallback response.

 Insights

 Rule-based chatbots are simple to build but limited in flexibility.
 They only respond to exact matches, so user input must be precise.
 This project demonstrates foundational programming concepts like loops and conditionals.
 It can be improved by:

   Adding more responses
   Using pattern matching
   Integrating NLP for smarter conversations

