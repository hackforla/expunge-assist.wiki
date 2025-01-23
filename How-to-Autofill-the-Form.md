# Autofill Tool: Using the Backtick Key (`)

The **autofill tool** is a useful way to quickly fill out all the form steps with sample data. Simply press the **backtick key** (`) while running the app locally, and it will automatically populate the form for you. This is handy when you’re testing or just need to quickly see how the form looks with data.

## Key Points

- **For development mode only:** This feature is only available when you're running the app locally in development mode.
- **Sample data:** The autofill tool pulls its data from the `sampleStepState` object, which gets its values from environment variables set in the `.env` file.
- **How it works:** Press the backtick key, and the form state gets updated with the sample data.
- **Best time to use:** It’s best to use the autofill tool on the homepage or early form pages (like "Welcome," "Before You Begin," and "Advice"). On later pages, grammar-related handlers might not auto-fill properly because they rely on changes you make to the input fields.

---

## How to Use the Autofill Tool

1. Set up your .env file
    - If you don’t already have the `.env.example` file, grab the example file here: [.env.example](https://github.com/hackforla/expunge-assist/blob/main/products/statement-generator/.env.example)
    - Duplicate the `.env.example` file and rename it `.env` so the app can access the environment variables.
    - Make sure your `.env` file is in the same directory as `package.json` (it should be located in `products/statement-generator/`).
2. Run the website locally. 
    - Start up your development server like usual!
3. **Press the backtick key (`):**
    - While on the homepage or one of the first form pages, just press the backtick key (`) to autofill the forms with sample data.
    - If you press it on later pages, it will still autofill, but grammar-related handlers (which rely on user input) won’t trigger.
4. **Check the form:**
- As you continue through the form pages, you should see all the form fields filled in with the sample data.

### A Few Notes

- The autofill tool is mainly for development and testing, so it might not fully simulate how a user would interact with the form, especially for things like grammar-related handlers.
- If the tool isn’t working, double-check that your `.env` file is in the right place with the right name.