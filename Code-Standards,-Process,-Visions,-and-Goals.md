# Overall Goal and Expectations

Our team goal is to clone the "Lunatic Apps Landing Page" and help each other learn. Our expectation is that each of us will submit a daily (M-F) standup (initially) and maintain a general understanding and desire to help one another through this process.

# Specific Goal

Create a responsive, and functionally complete copy of the "Lunatic" apps landing page.

- We'll attempt to copy the design and function of the page to the best of our abilities.
- If there's some function we can't copy, we'll leave a placeholder.
- Also, we can add to or modify the design if we feel we can do better.

# Vision

Work together, support one another, and learn from one another to finish our project.

# Process

- [Build-to-Learn (B2L) Process](https://medium.com/chingu/voyage-build-2-learn-roadmap-ba4e25dda59e)


# Standups

Daily (M-F) Slack "standups" answering these three questions:

- What I did today?
- What I’m working on tomorrow?
- Is there anything blocking my path? (ex. I need to learn x, I don’t understand y)

# GitHub Issues and Project Board

We will log issues in GitHub to assign tasks and discuss issues. We'll use GitHub Projects to keep track of the overall project.

# Our Stack

- HTML5
- CSS3
  - Bootstrap 4
  - Flexbox (if needed)
  - Grid (if needed)
- JavaScript
  - jQuery

# Git and GitHub Process

We will host the site from the `master` branch. All pull requests will be merged into the `dev` branch and once it's determined that the changes are successful, with no additional bugs (through manual testing), the project manager will merge from the `dev` branch to the `master` branch for publication.

Each person's work will be done in their local machine where they clone their team project repo and in a separate branch.

Our default branch must be `dev`.

# Specific Contribution/Merge Process

- We only merge into the `dev` branch. When all of us agree that `dev` is stable and bug-free, we'll merge the `dev` branch into the `master` branch.

- **@a2-zubair** will accept pull requests and merge into `dev` or `master`.

- All changes will be done in a `dev` branch in the contributor's private fork or clone of the project.

- The contributor will then create a pull request from the private fork into the `dev` branch of the main repo.

- The contributor will fix any merge conflicts that may come up while the pull request is waiting to be approved.

- Two team members must review and accept the code in order for the pull request to be accepted.

- **@a2-zubair** will accept the pull request and it will be merged into the `dev` branch when the pull 
    request:

    - meets the requirements above.
    - satisfies the coding standards.
    - shows that all merge conflicts have been resolved
      has been reviewed and approved by at least two team members.

- A pull request cannot be accepted and/or reviewed by the same person that created the pull request. So, for example, **@a2-zubair's** pull requests must follow this process, be reviewed by other team members, and be accepted by the team members when the pull request is ready. Than **@a2-zubair** will merge the pull request into `dev`.

# Coding Standards

## General

- The core purpose of the project is to clone the landing page from the project original link or screenshot and not to copy/paste code from the original site. Copy/pasted code will not be accepted for merging into the `dev` branch.

- We will use the original graphics, videos, and text where possible.

## HTML
- Large sections are separated with a comment formatted like this: `<!--SECTION NAME, BUILT BY NAME-->`
- Small chunks of code within sections are separated with a comment formatted like this: `<!--short name-->`
- Id names are simple and short. Long id names are formatted like this: `<div id="long-id-name"></div>`
- Class names are simple and short. Long class names are formatted like this: `<div class="long-class-name"></div>`
- All styles must be in the CSS file. No inline styles or `<style>` tag in the HTML file.
- All JS must be in the JS file. No scripts in the HTML file.

## CSS
- Id selectors are only used for JS. Never use an id selector for CSS styles.
- Class selectors are used for CSS styles.