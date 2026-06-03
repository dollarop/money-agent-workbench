# Reproduction Checklist

Follow this checklist to ensure that every vulnerability reported is clear, consistent, and easy for triagers and developers to reproduce.

## 1. Environment Setup
- [ ] List all necessary tools (e.g., Burp Suite, Postman, specific CLI tools).
- [ ] Specify the target environment (e.g., Localhost, Staging, Specific Branch).
- [ ] Provide any necessary configuration files or environment variables.

## 2. Step-by-Step Instructions
- [ ] Start from a clean state (e.g., new user account, cleared cache).
- [ ] Number each step clearly.
- [ ] Avoid jargon; use descriptive actions (e.g., "Click the 'Update Profile' button" instead of "Submit the form").
- [ ] Include screenshots or screen recordings for complex UI interactions.

## 3. Proof of Concept (PoC)
- [ ] Provide a standalone script (Python, JavaScript, Bash) if possible.
- [ ] Ensure all hardcoded values (IDs, tokens) are clearly marked for replacement.
- [ ] Include the expected *failed* output and the *successful* exploit output.

## 4. Verification
- [ ] Restart the environment and follow the steps once more to confirm they work.
- [ ] Verify that the vulnerability is not a result of a misconfigured local environment.

## 5. Documentation
- [ ] Include relevant HTTP request/response logs.
- [ ] Highlight the specific line of code or logic that is being exploited.
