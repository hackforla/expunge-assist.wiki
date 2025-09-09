# Letter Generator

## About the letter generator
The letter generator is the actual function of Expunge Assist. The letter generator asks users information that can be compiled into a declaration letter that can be submitted to a judge as part of the record clearance process.

Users progress through the letter generator sections in this order: 
- Initial static informational pages
- Introductory input dynamic pages to capture basic personal information and involvements since conviction
- Conditional involvement input dynamic pages capturing information based on involvement selections
- Final input dynamic pages to capture future goals and reasons for seeking expungement
- Final review and download of the generated personalized letter

The users progress through the pages by entering the required information (if present) and pressing the `Next` button. The user can navigate backwards in the flow by pressing the `Back` button. Data entered in previous pages will be retained and viewable during backwards navigation in the same session. The flow always follows the same sequence, but users only visit the **Involvement Sub-Pages** they select in the Involvement Selection page.

On pages that collect text input from the user, the letter generator tool will take the input text and format it into a paragraph for the letter. After each of these pages, the user will be prompted to review and optionally edit the paragraph before continuing. The user has the ability to review and edit all generated paragraphs at the end of the flow. 

Initial URL: /form/intro

## Technical details
- Backward navigation with the `Back` button on the page retains all entered data throughout the flow
- Browser navigation (refresh, back, etc.) will cause data loss
- Data is not retained once the browser session is closed

## Letter Generator Sections

### 1. Initial Static Informational Pages
These pages appear for all users in this sequence to provide essential guidance before beginning the letter generation process.

| Page | Purpose |
|------|---------|
| Welcome | Tool overview and editing capabilities |
| Before you begin | Eligibility confirmation, time expectations, navigation warnings |
| Advice | Writing guidance for professional, effective declarations |

<details>
<summary>Screenshots</summary>
<img width="945" height="871" alt="1_welcome" src="https://github.com/user-attachments/assets/1eb0c479-b3d7-49a8-ad39-2069ef07dfa9" />
<img width="945" height="871" alt="2_before" src="https://github.com/user-attachments/assets/9b4a7321-c0ad-4744-85db-88916fa7ff56" />
<img width="945" height="871" alt="3_advice" src="https://github.com/user-attachments/assets/8f2dbf30-7d8d-4131-9c06-44122c32aeb7" />

</details>

### 2. Introductory Input Pages
These pages collect basic user information and determine the included involvement options for each user. The involvement selection page requires the user to select at least one option before forward navigation becomes available.

| Page | Collects | Paragraph Preview |
|------|----------|-------------------|
| Introduction | Name, age, veteran status | Yes |
| Involvement Selection | Activities since conviction (checkboxes) | No |

<details>
<summary>Screenshots</summary>
<img width="945" height="871" alt="4_intro" src="https://github.com/user-attachments/assets/cbbe7a3d-5868-4eea-aab7-907ac0d6f8f2" />
<img width="945" height="871" alt="4_intro_preview" src="https://github.com/user-attachments/assets/a7857fbe-5a9c-4728-a293-75d27c39e7c1" />
<img width="945" height="871" alt="5_intro_modal" src="https://github.com/user-attachments/assets/7db6961a-0f50-4fab-9966-f621b4159e0a" />
<img width="945" height="871" alt="6_involvement" src="https://github.com/user-attachments/assets/93e89ce4-d2b3-4dc1-9283-bbc042da7457" />


</details>

### 3. Involvement Details Pages
These pages conditionally appear only if the involvement category is selected in the Involvement Selection page. Each involvement category follows the same pattern: the user enters the specified information on an input page, then is presented with an editable preview page. Upon completion, they navigate to the next selected involvement category or to the "Final Information" pages if all involvement options have been completed.

| Page | Collects | Paragraph Preview |
|------|----------|-------------------|
| Employment | Job details, company, title, responsibilities | Yes |
| Unemployment | Employment challenges, job search efforts | Yes |
| Self-improvement | Activity name, importance/impact | Yes |
| Education | School/program, subject, motivation | Yes |
| Parenting | Number of children, parenting impact | Yes |
| Community service | Organization, role, volunteer impact | Yes |
| Something else | Other activities, importance | Yes |

<details>
<summary>Screenshots</summary>
<img width="945" height="871" alt="7_job" src="https://github.com/user-attachments/assets/f748cb83-edaa-45a0-a599-ad1afed8a56e" />
<img width="945" height="871" alt="8_job_preview" src="https://github.com/user-attachments/assets/2fd44b52-0668-43cb-be30-36f89796cabc" />
<img width="945" height="871" alt="9_unemployment" src="https://github.com/user-attachments/assets/4711702b-9d57-4180-b6b8-13ae3c8e21da" />
<img width="945" height="871" alt="10_unemployment_preview" src="https://github.com/user-attachments/assets/2ef12aa6-ca8b-4f82-b44a-f65f6dd073f8" />
<img width="945" height="871" alt="11_self_improvement" src="https://github.com/user-attachments/assets/af3792c9-d306-48f3-9f8a-1144252848e1" />
<img width="945" height="871" alt="12_self_improvement_preview" src="https://github.com/user-attachments/assets/d90e9df8-8d1d-4310-b533-e4096489de72" />
<img width="945" height="871" alt="13_education" src="https://github.com/user-attachments/assets/fcd36f42-89cc-4846-b133-42fee7d205de" />
<img width="945" height="871" alt="14_education_preview" src="https://github.com/user-attachments/assets/cb9041e5-6d4d-45a3-92e7-83c48e5b6877" />
<img width="945" height="871" alt="15_parenting" src="https://github.com/user-attachments/assets/e89a1da7-4300-4e82-b007-e660e5948d28" />
<img width="945" height="871" alt="16_parenting_preview" src="https://github.com/user-attachments/assets/6f96785f-d598-4d09-9aa1-a3944e6d1ac4" />
<img width="945" height="871" alt="17_community_service" src="https://github.com/user-attachments/assets/94b04c85-8bbf-43cf-8a53-a685cd132325" />
<img width="945" height="871" alt="18_community_service_preview" src="https://github.com/user-attachments/assets/a77a5b11-6f43-4c36-bfb9-324e9dfb6517" />
<img width="945" height="871" alt="19_something_else" src="https://github.com/user-attachments/assets/d378ca87-4181-4b5c-8516-33e74ff90e39" />
<img width="945" height="871" alt="20_something_else_preview" src="https://github.com/user-attachments/assets/6403609b-bdd2-4198-ac65-96096e8e9d13" />
<img width="945" height="871" alt="21_involvement_complete_modal" src="https://github.com/user-attachments/assets/d3b5ee87-d9f3-4acd-b8e9-d204240fa8b9" />


</details>

### 4. Final Information Pages
These pages capture the user's goals and motivation for seeking expungement. The pages follow the same flow: input to preview/edit flow.

| Page | Collects | Paragraph Preview |
|------|----------|-------------------|
| Future Goals | Life improvement goals, progress toward reaching goals | Yes |
| Why (clear your record) | Expungement motivation, negative record impact on goals | Yes |

<details>
<summary>Screenshots</summary>
<img width="945" height="871" alt="22_future_goals" src="https://github.com/user-attachments/assets/ba862953-c6f5-4aa7-bf4d-0d93b3f09696" />
<img width="945" height="871" alt="23_future_goals_preview" src="https://github.com/user-attachments/assets/ea687e8c-12dc-400c-ad55-493343c1d553" />
<img width="945" height="871" alt="24_future_goals_complete_modal" src="https://github.com/user-attachments/assets/9d90370c-d7cf-478b-b6b6-8026a2587cca" />
<img width="945" height="871" alt="25_why" src="https://github.com/user-attachments/assets/6fce4b27-e137-4d42-90f9-eccfad325ff0" />
<img width="945" height="871" alt="25_why_preview" src="https://github.com/user-attachments/assets/45c23c83-cfd0-4659-bdae-e7fc98fbe519" />
<img width="945" height="871" alt="26_why_done_modal" src="https://github.com/user-attachments/assets/14484303-1df1-4538-a1fd-2d7aa9081761" />

</details>

### 5. Review and Download Pages
These final pages allow comprehensive review and completion of the letter generation process. The review page allows the user to edit all of the previously generated letter paragraphs. The Preview and Download allows the user to view the generated letter, and download it after checking a liability release.

| Page | Purpose |
|------|---------|
| Finalize | Review and edit all generated sections |
| Preview and Download | Display final letter and provide download options |

<details>
<summary>Screenshots</summary>
<img width="945" height="2144" alt="27_finalize" src="https://github.com/user-attachments/assets/e5f3e5a4-eeb4-47b9-a9e8-6dc649eead2b" />
<img width="945" height="1541" alt="28_preview" src="https://github.com/user-attachments/assets/dc0defa1-1d18-4497-bc40-145e326695f2" />

</details>