# Introduction

Reviewing pull requests (PRs) is a crucial part of maintaining code quality and fostering collaboration within an open-source project.

## Table of Contents

* [Introduction](#Introduction)
* [Process](#Process)
   * [Access the Pull Request List](#Access-the-pull-request-list)
   * [Select a Pull Request to review](#Select-a-Pull-Request-to-review)
   * [Assign yourself as a reviewer](#Assign-yourself-as-a-reviewer)
   * [Understand the Requested Changes](#Understand-the-requested-changes)
   * [Review the Changes Locally](#Review-the-changes-locally)
   * [Request Changes or Approve](#Request-changes-or-approve)
   * [Collaborate with the Author](#Collaborate-with-the-Author)
   * [Final Approval and Merge](#Final-approval-and-merge)


# Process

Here's a comprehensive guide on effectively reviewing pull requests in our repository:

## Access the Pull Request List

Navigate to the Pull Requests tab on the GitHub repository page.

<details>
<summary>Click here to see the PR tab on Github</summary>

![tab](https://github.com/hackforla/expunge-assist/assets/21321101/3ed5ed71-4ee6-4fd6-bc1e-a2ee286cf182)

</details>

<br>

## Select a Pull Request to review

<details>
<summary>Make sure the filters `is:pr` and `is:open` are active.</summary>

![filters](https://github.com/hackforla/expunge-assist/assets/21321101/7dc42668-6394-43a3-be2e-0714f45607fd)


</details>
<details>

<summary>Click on a Pull Request to review.</summary>


![pr](https://github.com/hackforla/expunge-assist/assets/21321101/95c66108-e2ba-4414-8667-4846515e9a7d)



</details>

<br>

## Assign yourself as a reviewer

<details>
<summary>Click here to assign yourself.</summary>

![assign](https://github.com/hackforla/expunge-assist/assets/21321101/ec419d90-0be7-485b-a13c-097ad2e4d2f9)


</details>


<br>

## Understand the Requested Changes

<details>
<summary>Navigate to the linked issue that the Pull Request fixes to understand the requested changes.</summary>

![Screen Shot 2024-02-08 at 10 32 33 AM](https://github.com/hackforla/expunge-assist/assets/21321101/943012df-74a9-46f7-b54b-ab58e6924b48)
![Screen Shot 2024-02-08 at 10 32 42 AM](https://github.com/hackforla/expunge-assist/assets/21321101/7e5e4205-c2b4-4105-a2c2-262961ad1102)

</details>

<details>
<summary>Review the list of files changed to see how the issue was fixed.</summary>
    
![files](https://github.com/hackforla/expunge-assist/assets/21321101/cd9da560-ab52-420b-85e7-0aaacbe86dcb)

</details>

<br>

## Review the Changes Locally

Checkout the branch listed in the PR with `git checkout <remote_branch_name>` and run the app locally with `npm run start` to see the changes. Ask yourself these questions:

    1. Does it solve the issue listed?
    2. Does it adhere to Expunge Assist's existing coding conventions?
    3. Should it be refactored?

<br>

## Request Changes or Approve

Start a formal review on the pull request.

- **Comments:**
   - Leave a comment on the PR conversation, or add inline comments directly on the code for specific suggestions or questions.
   - Use clear and constructive language to communicate feedback.

- **Overall Feedback:**
   - Summarize your overall impressions of the pull request.
   - Highlight any significant concerns or areas for improvement.

- **Approval:**
   - If the pull request meets the project's standards and requirements, approve it.
   - Provide a clear rationale for your approval.
   - Assign it to the Dev Lead to be merged.

- **Changes Requested:**
   - If the PR needs updates, leave specific comments on the PR for the developer to address. Tag the developer and update status to `request changes`.

<br>

## Collaborate with the Author

- **Discussion:**
   - Engage in a constructive dialogue with the author to clarify any feedback or questions.
   - Offer assistance and guidance to help resolve any issues identified during the review process.

<br>

## Final Approval and Merge

- **Dev Lead Review:**
   - Once all feedback has been addressed, the pull request can be assigned to the Dev Lead for final review and merging into the appropriate branch.
- The Dev Lead ensures that the changes align with the project's goals and standards before merging.

Providing thorough and constructive feedback helps maintain code quality and supports a collaborative development environment. 

Happy reviewing!

