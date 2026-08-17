# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1:

Why is it unsafe to make requests to a third-party API (like Giphy) directly from frontend JavaScript code? What specific risk does this create, and how can a malicious user exploit it?

**Your answer here**:

---
- It is unsafe to make direct requests to a third party API from the frontend JS code because anything in the frontend is visible and accessible to anyone on the internet. Users can easily find your API key by using inspect on the browser. API keys may charge per request and users might use your key and build up charges. And also API keys have request limits, hackers might max our your request which can cause your application to stop working for legitimate users.

## Question 2:

What is the proxy server strategy? How does it help avoid exposing API Keys in client-side code while still providing access to APIs that require keys?

**Your answer here**:
- A **Proxy Server Strategy** is where we use an intermediary server as a middleman between the client and the backend servers in order to enhance security performance and scalability. It prevents API keys from reaching the client.
- The frontend sends a request to the proxy server, your proxy server thats running in a secure enviroment intercepts the request, retrieves the API key that is stored in an enviroment variable and attaches it to the header or body before moving the request to its final destination. The third party service then responds to the proxy server and sends the data back to the client, ensuring the API key stays on your server.
---

## Question 3:

What is an environment variable, and why do we store API keys in a .env file instead of directly in source code? What role does .gitignore play in this setup, and what could go wrong if the .env file were accidentally committed to GitHub?

**Your answer here**:

---
- An enviroment variable (`.env`)is a dynamic value stored outside of your applications code. Its used to store sensitive server side data like API keys. The reason we store API keys in a `.env` file instead of directly in source code, is to avoid leaking it to the public.

- `.gitignore` tells git which files to ignore and never track. If an .env file was commited your api key would instantly be compromised, users can use your API key and run up charges for everytime its used or they can delete your user database.
