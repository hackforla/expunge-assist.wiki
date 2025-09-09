# Home / Landing Page
## About this page
- This is the site landing page encountered on navigating to [expungeassist.org](https://expungeassist.org/)
- This page is intended to give the user an overview of the functionality of Expunge Assist letter generator tool, with details on: 
    - What the tool is
    - How the tool works
    - What the outcomes look like
    - Site security details
    - Answers to frequently asked questions
    - Contact email
- This page is also the starting hub for navigating to the letter generator tool, FAQ page, or About Us page.

## URLs
- Production URL: https://expungeassist.org/
- GitHub location: https://github.com/hackforla/expunge-assist/blob/main/products/statement-generator/src/pages/Landing.tsx
- Figma Design: https://www.figma.com/design/hYqRxmBVtJbDv9DJXV6nra/Expunge-Assist-Main-Figma?node-id=8543-105856&t=dsx2x0BUfHCWuxRG-0

## Issue Label
* Issue label on Issue tab: https://github.com/hackforla/expunge-assist/issues?q=state%3Aopen%20label%3A%22p-feature%3A%20landing%20page%22
* Issue label on Project board: https://github.com/orgs/hackforla/projects/77/views/1?filterQuery=label%3A%22p-feature%3A+landing+page%22

## Technical Details
- React functional component using Material-UI styling
- Contains 8 content sections with mobile and desktop layouts
- Content includes navigation buttons to `Welcome`, `About Us`, `Privacy Policy` and `FAQ`.
- Contact Us button opens mailto link to `expungeassist@hackforla.org` 
- This page can be reached by clicking the `Home` button in the header.
- All endpoints that don't exist are sent to a 404 error page that redirects back to this page
- No user input or data storage

## Screenshot
<img width="1029" height="4293" alt="ea_landing" src="https://github.com/user-attachments/assets/ff186190-067b-4d72-9e5d-9d80c8a132e7" />
