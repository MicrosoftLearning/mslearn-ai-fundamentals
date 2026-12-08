---
lab:
  title: Get started with AI-assisted coding using GitHub Copilot 
  description: Use GitHub Copilot to generate code for an application.
  duration: 20 minutes
  level: 200
  islab: true
  status: released
  primarytopics:
    - GitHub Copilot
---

# Get started with AI-assisted coding using GitHub Copilot

In this exercise, you'll use aitHub Copilot to create a simple application.

This exercise should take approximately **20** minutes to complete.

> **Note**: This exercise requries a [GitHub Copilot plan](https://github.com/features/copilot/plans){:target="_blank"}!

## Generate code with GitHub Copilot

GitHub Copilot is an AI assistant that can generate code based on natural language descriptions of the applications and features you want to build.

1. In a web browser, sign into [GitHub Copilot](https://github.com/copilot){:target="_blank"} at `https://github.com/copilot` using your GitHub credentials (or sign up for a new account if you don't already have one).

    The GitHub Copilot site should look similar to this.

    ![Screenshot of the GitHub Copilot site.](./media/github-copilot.png)

1. In the chat pane, enter the following prompt:

    ```prompt
   Create a "Bill Splitter" app as a single HTML and JavaScript web page in which a user can enter a total amount for a restaurant bill and the number of people splitting it. The app should calculate the amount that each person should pay.
    ```

1. Wait while GitHub Copilot considers the prompt and generates the required code.

    ![Screenshot of the GitHub Copilot site with generated code.](./media/github-copilot-generated-code.png)

1. Use the **Download file** button above the generated code to save the HTML file that has been generated to your local hard disk (it doesn't matter where)
1. Open the downloaded file in a Web browser to test the application.

    ![Screenshot of a bill splitter app generated using GitHub Copilot.](./media/github-coded-app.png)

## Modify code with GitHub Copilot

1. Return to the GitHub Copilot page, and enter the following prompt:

    ```prompt
   Update the app to add a slider under the bill total so the user can specify a tip percentage (from 0% to 100% with a default of 20%). The calculated per-person amount should reflect the total including the tip.
    ```

1. Wait for GitHub Copilot to complete the updates, and note that a new version of the HTML file has been generated.

1. Download the new version of the app, replacing the original file, and test it.

    ![Screenshot of the updated bill splitter app generated using GitHub Copilot.](./media/github-coded-app-v2.png)

## Explain code with GitHub Copilot

1. Return to the GitHub Copilot page, and enter the following prompt:

    ```prompt
   Create a summary explanation of the code in the app describing what it does and how it works.
    ```

1. View the response, which should provide an explanation of the code that was generated.

## Summary

In this exercise, you used GitHub Copilot to generate, modify, and explain application code.

While the functionality in the GitHub Copilot web interface offers a simple AI-assisted coding experience, for most real-world development tasks you can take advantage of more comprehensive functionality in the GitHub Copilot application or command line interface, or by using the GitHub Copilot integration in popular development tools like Visual Studio Code. You'll find more details and download options in the [GitHub Copilot page](https://github.com/features/copilot){:target="_blank"}.